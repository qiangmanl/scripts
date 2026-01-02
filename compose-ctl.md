```bash
#!/bin/bash

set -euo pipefail
file="cpsctl.sh"
SCRIPT_DIR="$(cd "$(dirname "$0")" && pwd)"
for item in $SCRIPT_DIR/*; do

    if [[ -d "$item" && -f "$item/$file" ]]; then

        cp "$SCRIPT_DIR/$file" "$item/$file"
	echo "update to $item"
    fi
done
```
```bash
#!/bin/bash

set -e
COMPOSE_FILES=()
while IFS= read -r line; do
    [[ -n "$line" ]] && COMPOSE_FILES+=("-f $line")
done < compose-orders.txt

compose_cmd() {
    docker-compose ${COMPOSE_FILES[@]} $@
}

case "$1" in
    "new")
        compose_cmd down &&
        ./build.sh && 
        compose_cmd up -d
        ;;
    "up")
        compose_cmd up -d
        ;;
    "down") 
        compose_cmd down
        ;;
    "rm") 
        compose_cmd down -v
        ;;
    "fd")
        compose_cmd down --remove-orphans
        ;;
    "restart")
        compose_cmd down
        compose_cmd up -d
        ;;
    "ps")
        compose_cmd ps
        ;;
    "logs")
        compose_cmd logs -f
        ;;
    "stats")
        containers=$(compose_cmd ps -q)
        if [[ -n "$containers" ]]; then
            docker stats $containers
        else
            echo "没有正在运行的容器"
        fi
        ;;
    *)
        echo "Docker Compose 管理脚本"
        echo ""
        echo "用法: $0 [command]"
        echo ""
        echo "命令:"
        echo "  up       启动所有服务（后台模式）"
        echo "  down     停止所有服务"
        echo "  fd    强制停止所有服务（清理孤儿容器）"
        echo "  restart  重启所有服务"
        echo "  logs     查看日志"
        echo "  ps       列出所有服务状态"
        echo "  stats    查看资源使用情况"
        ;;
esac
```
```
#compose-orders.txt in project root 
network.yaml
third/pocketbase/compose.yaml
third/reception/compose.yaml
```
