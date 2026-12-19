# 第 11 题 · 豚豚帮我找人带饭

从一句话提取餐品、地点、时间和积分，补齐任务卡后再授权发送。以虚构角色和模拟积分展示候选筛选、双方确认、履约及互评。共享运行环境保留其他互助模块，第 11 题入口为 /demo/11?practice=new 。

在根目录准备 data 和 .cache 两个空目录。使用 Python 3.14 和 Node 24，在根目录运行以下命令。

    python -m pip install -r backend/requirements.txt
    python -m uvicorn backend.main:app --host 127.0.0.1 --port 8001

另一终端进入 frontend 运行 npm ci 和 npx vite。打开 http://127.0.0.1:3001/demo/11?practice=new 。自由操作入口 /order-11，管理页 /admin。

本地规则演示无需付费接口。多代理进程模式另用 python -m backend.serve 启动，需预留本机端口。可选本地语言模型权重未打包，使用时需在 agent 安装依赖并自行提供 agent/models/LFM2.5-1.2B-Instruct-Q4_K_M.gguf。请勿上传个人资料或实际交易信息。

