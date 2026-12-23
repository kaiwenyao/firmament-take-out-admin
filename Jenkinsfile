// 在 Node 工具容器里执行命令
def nodeRun(String cmd) {
    withEnv(["NODE_CMD=${cmd}"]) {
        sh '''
        docker run --rm --init \\
            --user "$(id -u):$(id -g)" \\
            --cpus 2 --memory 4g \\
            -v "$WORKSPACE:$WORKSPACE" -w "$PWD" \\
            -e HOME=/tmp -e CI=true -e NO_COLOR=1 \\
            --entrypoint sh "$NODE_IMAGE" -euc "$NODE_CMD"
        '''
    }
}

pipeline {
    // 在标签为 docker-builder 的常驻 Jenkins 节点上运行（直接使用节点的 Docker，不再创建
    // Kubernetes Pod）。Node / Maven 等工具由 docker run 提供：工作区按相同路径挂载，容器
    // 使用 Agent 的 uid/gid，这样 cleanWs() 才能删掉它们写出的全部文件。
    agent { label 'docker-builder' }

    options {
        skipDefaultCheckout()
        timeout(time: 30, unit: 'MINUTES')
        timestamps()
        // 同一分支串行构建，避免两次部署互相覆盖
        disableConcurrentBuilds()
    }

    environment {
        // 从 Jenkins Credentials 中读取
        DOCKER_USERNAME = credentials('docker-username')
        NODE_IMAGE = 'node:24-alpine'
        CONTAINER_NAME = "firmament-admin"
        HOST_PORT = "80"
    }
    
    stages {
        stage('1. 拉取代码') {
            steps {
                checkout scm
            }
        }
        
        stage('2. 代码检查') {
            steps {
                echo '正在运行代码检查...'
                nodeRun 'npm ci'
                nodeRun 'npm run lint'
                // 运行单元测试并强制覆盖率阈值（不达标则构建失败）
                echo '正在运行单元测试并检查覆盖率...'
                nodeRun 'npm run test:coverage'
            }
        }
        
        stage('3. 构建项目') {
            steps {
                echo '构建前端项目...'
                nodeRun 'npm run build'
            }
        }
        
        stage('4. 构建并推送 Docker 镜像') {
            when {
                // 镜像只有 latest 一个标签：仅 main 可以推送，避免其他分支覆盖线上镜像
                allOf {
                    branch 'main'
                    not { changeRequest() }
                }
            }
            steps {
                script {
                    // 用户端 URL 存放在 secret file 凭证 'firmament-take-out-admin'
                    // 中，文件是 env 格式的键值对（VITE_USER_CLIENT_URL=<URL>）。
                    // 按 key 解析出 value 传给 --build-arg；key 不存在时为空，
                    // 应用内会回退到 http://localhost:5173。
                    withCredentials([
                        usernamePassword(credentialsId: 'docker-hub-credentials', usernameVariable: 'DOCKER_USER', passwordVariable: 'DOCKER_PASS'),
                        file(credentialsId: 'firmament-take-out-admin', variable: 'USER_CLIENT_URL_FILE')
                    ]) {
                        sh '''
                            # 节点是常驻的：登录信息放在工作区之外的临时目录，用完即删
                            export DOCKER_CONFIG="$WORKSPACE_TMP/docker-config"
                            trap 'rm -rf "$DOCKER_CONFIG"' EXIT
                            mkdir -p "$DOCKER_CONFIG"
                            echo "$DOCKER_PASS" | docker login -u "$DOCKER_USER" --password-stdin
                            VITE_USER_CLIENT_URL="$(sed -n 's/^VITE_USER_CLIENT_URL=//p' "${USER_CLIENT_URL_FILE}" | tail -n 1 | tr -d '\\r"')"
                            docker build \
                                --build-arg VITE_USER_CLIENT_URL="${VITE_USER_CLIENT_URL}" \
                                -t ${DOCKER_USER}/firmament-admin:latest -f Dockerfile .
                            docker push ${DOCKER_USER}/firmament-admin:latest
                        '''
                    }
                }
            }
        }
        
        stage('5. 部署到服务器') {
            when {
                // 只有同时满足：是 main 分支 且 不是 PR 请求
                allOf {
                    branch 'main'
                    not { changeRequest() }
                }
            }
            steps {
                echo '🚀 生产环境部署启动...'
                withCredentials([
                    sshUserPrivateKey(credentialsId: 'hz-ssh-key', keyFileVariable: 'SSH_KEY', usernameVariable: 'SSH_USER'),
                    string(credentialsId: 'hz-host', variable: 'SERVER_HOST'),
                    string(credentialsId: 'firmament-server-host', variable: 'FIRMAMENT_SERVER_HOST'),
                    string(credentialsId: 'firmament-server-port', variable: 'FIRMAMENT_SERVER_PORT'),
                    usernamePassword(credentialsId: 'docker-hub-credentials', usernameVariable: 'DOCKER_HUB_USER', passwordVariable: 'DOCKER_HUB_PASS')
                ]) {
                    // 部署脚本经 SSH 标准输入直接执行，不在构建机或服务器上留下含密码的文件；
                    // 私钥直接使用 Jenkins 的临时凭据文件，不复制到共用的 ~/.ssh。
                    // 参数用 base64 传递，避免特殊字符破坏引号。
                    sh '''
                    set +x  # keep encoded credentials out of the log
                    b64() { printf '%s' "$1" | base64 | tr -d '\\n'; }
                    ssh -i "$SSH_KEY" -o IdentitiesOnly=yes -o BatchMode=yes -o StrictHostKeyChecking=accept-new "$SSH_USER@$SERVER_HOST" \\
                        "PASS_B64=$(b64 "$DOCKER_HUB_PASS") USER_B64=$(b64 "$DOCKER_HUB_USER") IMAGE_B64=$(b64 "$DOCKER_USERNAME/firmament-admin:latest") NAME_B64=$(b64 "$CONTAINER_NAME") HOST_B64=$(b64 "$FIRMAMENT_SERVER_HOST") PORT_B64=$(b64 "$FIRMAMENT_SERVER_PORT") bash -s" <<'REMOTE'
set -e
IMAGE=$(echo "$IMAGE_B64" | base64 -d)
CONTAINER_NAME=$(echo "$NAME_B64" | base64 -d)

echo "正在登录 Docker Hub..."
echo "$PASS_B64" | base64 -d | docker login -u "$(echo "$USER_B64" | base64 -d)" --password-stdin

echo "正在拉取镜像..."
docker pull "$IMAGE"

# 先确认反向代理的网络存在，再删除旧容器：NPM 通过容器名访问网站
docker network inspect nginx-proxy-manager_default >/dev/null

echo "清理旧容器..."
docker rm -f "$CONTAINER_NAME" || true

echo "启动新容器..."
docker run -d \\
  --name "$CONTAINER_NAME" \\
  --restart unless-stopped \\
  --network firmament_app-network \\
  -e FIRMAMENT_SERVER_HOST="$(echo "$HOST_B64" | base64 -d)" \\
  -e FIRMAMENT_SERVER_PORT="$(echo "$PORT_B64" | base64 -d)" \\
  "$IMAGE"
docker network connect nginx-proxy-manager_default "$CONTAINER_NAME"

echo "部署完成！"
REMOTE
                    '''
                }
            }
        }
    }

    post {
        success {
            echo "✅ 构建和部署成功！"
        }
        failure {
            echo "❌ 构建或部署失败，请检查日志"
        }
        always {
            cleanWs() // 清理工作空间
        }
    }
}
