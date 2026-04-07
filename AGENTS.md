## Basic Rules
总是使用中文回答用户；
当前文件用来向Agent提供项目的基本信息，每次进行编码都需要查看当前文件

## Project Overview
这是一个个人的agent项目

## Project Structure
```
.
├── src/
│   └── index.ts          # 入口文件
├── biome.json            # Biome 配置
├── tsconfig.json         # TypeScript 配置
├── package.json
└── pnpm-lock.yaml
```

## Tools & Commands
- 包管理：**pnpm**
- 语言：**TypeScript**（strict mode）
- 运行时：**tsx**（直接执行 TS，无需预编译）
- 代码格式化与检查：**Biome**
- Git Hooks：**simple-git-hooks** + **lint-staged**
- 参数校验：**Zod**

### 常用命令
```bash
# 安装依赖
pnpm install

# 运行入口文件
pnpm start

# 格式化代码
pnpm format

# Lint 并自动修复
pnpm lint

# 一键检查并修复（format + lint + organize imports）
pnpm check

# CI 专用检查（不写入，失败返回非零退出码）
pnpm check:ci
```

### Git Hooks
- 每次 `git commit` 前会自动对**暂存区文件**运行 `biome check --write`
- 若 Biome 修复了文件，需重新 `git add` 后再提交
- 若存在无法自动修复的错误，提交会被阻断
- 跳过 hook 提交：`SKIP_SIMPLE_GIT_HOOKS=1 git commit -m "xxx"`

### 新增依赖
```bash
pnpm add <pkg>
pnpm add -D <pkg>
```

## Enviroment
用户的开发环境是Windows ，优先使用 powershell 指令

## Code Style
- TypeScript strict mode
- Biome for linting and formatting (single quotes, semicolons, 88 char line width)
- Avoid `any` type
- Use Zod schemas for tool parameters
