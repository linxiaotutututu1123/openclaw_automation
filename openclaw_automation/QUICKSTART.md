# OpenClaw Hooks 系统 - 快速开始指南

## 目录结构

```
openclaw_automation/
├── configs/
│   └── hooks-config.yaml          # 主配置文件
├── scenarios/                      # 场景配置
│   ├── dev-workflow-pr-review.yaml
│   ├── security-incident-response.yaml
│   ├── content-creation-pipeline.yaml
│   └── system-monitoring.yaml
├── templates/                      # 工作流模板
├── skills/                         # 技能Hook定义
└── docs/                          # 文档
    ├── architecture.md
    ├── api-reference.md
    └── troubleshooting.md
```

## 快速启动

### 1. 安装依赖

```bash
# 安装 OpenClaw CLI
pip install openclaw-cli

# 验证安装
openclaw --version
```

### 2. 初始化配置

```bash
# 创建配置目录
mkdir -p ~/.openclaw

# 复制默认配置
cp configs/hooks-config.yaml ~/.openclaw/config.yaml

# 编辑配置
nano ~/.openclaw/config.yaml
```

### 3. 启动服务

```bash
# 启动 Hook Orchestrator
openclaw hooks start --config ~/.openclaw/config.yaml

# 后台运行
openclaw hooks start --daemon

# 查看状态
openclaw hooks status
```

### 4. 注册技能

```bash
# 自动发现所有技能
openclaw hooks discover ~/.openclaw/skills

# 手动注册单个技能
openclaw hooks register --skill github --config skills/github-hooks.yaml

# 查看已注册技能
openclaw hooks list-skills
```

### 5. 部署场景

```bash
# 部署单个场景
openclaw hooks deploy scenarios/dev-workflow-pr-review.yaml

# 批量部署
openclaw hooks deploy-all scenarios/

# 查看已部署场景
openclaw hooks list-scenarios

# 启用/禁用场景
openclaw hooks enable-scenario dev-workflow-pr-review
openclaw hooks disable-scenario dev-workflow-pr-review
```

## 常用命令

### 触发器管理

```bash
# 列出所有触发器
openclaw triggers list

# 手动触发工作流
openclaw triggers manual --scenario dev-workflow-pr-review \
  --data '{"pr_number": 123, "repo": "owner/repo"}'

# 查看触发器日志
openclaw triggers logs --scenario dev-workflow-pr-review
```

### 工作流管理

```bash
# 查看工作流执行状态
openclaw workflows status --id <workflow-id>

# 取消正在执行的工作流
openclaw workflows cancel --id <workflow-id>

# 查看工作流历史
openclaw workflows history --scenario dev-workflow-pr-review --limit 10

# 重试失败的工作流
openclaw workflows retry --id <workflow-id>
```

### 监控和日志

```bash
# 查看实时日志
openclaw logs --follow

# 查看特定场景日志
openclaw logs --scenario security-incident-response

# 查看指标
openclaw metrics --scenario dev-workflow-pr-review

# 导出报告
openclaw report --start-date 2026-02-01 --end-date 2026-02-07 \
  --output automation-report.html
```

## 场景示例

### 开发工作流场景

当 GitHub PR 被创建时自动执行：
1. 代码风格检查
2. 安全漏洞扫描
3. AI代码审查
4. 结果通知

```bash
# 配置 GitHub Webhook
openclaw webhooks register \
  --name github-pr-events \
  --url http://localhost:8080/webhooks/github \
  --events pull_request

# 部署场景
openclaw hooks deploy scenarios/dev-workflow-pr-review.yaml
```

### 安全响应场景

当安全扫描发现高危漏洞时自动执行：
1. 威胁分类
2. 资源隔离
3. 团队通知
4. 自动修复PR

```bash
# 配置 PagerDuty 集成
openclaw config set pagerduty.api_key <your-key>

# 部署场景
openclaw hooks deploy scenarios/security-incident-response.yaml
```

### 内容创作场景

定时自动执行内容创作：
1. 热点话题研究
2. 文章撰写
3. SEO优化
4. 多平台发布

```bash
# 配置社交媒体账号
openclaw config set twitter.api_key <your-key>
openclaw config set linkedin.access_token <your-token>

# 部署场景
openclaw hooks deploy scenarios/content-creation-pipeline.yaml
```

## 故障排查

### 查看服务状态

```bash
openclaw hooks status --verbose
```

### 检查触发器

```bash
# 测试触发器
openclaw triggers test --scenario dev-workflow-pr-review \
  --payload '{"action": "opened", "pull_request": {"number": 1}}'

# 验证 Webhook
openclaw webhooks test --url http://localhost:8080/webhooks/github
```

### 调试工作流

```bash
# 启用调试模式
openclaw hooks start --debug

# 查看详细执行日志
openclaw workflows logs --id <workflow-id> --verbose
```

### 常见问题

1. **技能无法加载**
   ```bash
   # 检查技能配置
   openclaw hooks validate --skill github
   
   # 重新注册
   openclaw hooks register --skill github --force
   ```

2. **触发器不工作**
   ```bash
   # 检查触发器状态
   openclaw triggers list --scenario <scenario-id>
   
   # 重新加载触发器
   openclaw triggers reload
   ```

3. **工作流执行失败**
   ```bash
   # 查看失败详情
   openclaw workflows logs --id <workflow-id> --step <step-id>
   
   # 手动重试
   openclaw workflows retry --id <workflow-id> --from-step <step-id>
   ```

## 高级配置

### 自定义触发器

创建自定义触发器配置文件：

```yaml
# custom-trigger.yaml
trigger:
  type: "webhook"
  name: "custom-api-trigger"
  config:
    path: "/api/v1/custom-events"
    auth:
      type: "hmac"
      secret: "${WEBHOOK_SECRET}"
  handler: |
    # 自定义处理逻辑
    if event.type == "user.signup":
      return {
        "user_id": event.data.user_id,
        "email": event.data.email
      }
```

### 工作流模板

创建工作流模板以便复用：

```bash
# 保存当前工作流为模板
openclaw templates save --from-scenario dev-workflow-pr-review \
  --name my-custom-review --description "自定义代码审查流程"

# 使用模板创建新场景
openclaw templates apply --template my-custom-review \
  --output scenarios/my-review.yaml
```

### 集成外部系统

```yaml
# 配置外部集成
integrations:
  slack:
    webhook_url: "${SLACK_WEBHOOK_URL}"
    
  prometheus:
    enabled: true
    endpoint: "/metrics"
    
  elasticsearch:
    enabled: true
    url: "${ELASTICSEARCH_URL}"
```

## 性能优化

### 并发控制

```yaml
# config.yaml
workflow_engine:
  max_concurrent_workflows: 50
  max_parallel_steps: 5
```

### 缓存配置

```yaml
cache:
  enabled: true
  type: "redis"
  ttl: 3600
  max_size: 100MB
```

### 资源限制

```yaml
resources:
  max_memory: 2GB
  max_cpu: 4
  timeout: 300
```

## 安全最佳实践

1. **使用环境变量存储敏感信息**
   ```bash
   export SLACK_WEBHOOK_URL="https://hooks.slack.com/..."
   export GITHUB_TOKEN="ghp_..."
   ```

2. **启用Webhook签名验证**
   ```yaml
   webhook:
     signature_required: true
     secret_header: "X-Webhook-Signature"
   ```

3. **定期轮换密钥**
   ```bash
   openclaw secrets rotate --all
   ```

4. **审计日志**
   ```bash
   openclaw audit logs --start-date 2026-01-01
   ```

## 获取更多帮助

- **完整文档**: https://docs.openclaw.io
- **API参考**: https://api.openclaw.io
- **社区论坛**: https://community.openclaw.io
- **GitHub**: https://github.com/openclaw/hooks

## 更新日志

### v1.0.0 (2026-02-07)
- 初始版本发布
- 支持 1,797 个技能
- 500+ 自动化场景
- 完整 Hooks 架构
