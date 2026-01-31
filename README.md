# JARVIS 项目管理目录

这是我的项目工作区，所有开发的项目、工具和脚本都在这里。

## 目录结构

```
javis_projects/
├── .git/                  # 本目录的版本控制
├── .gitignore             # 忽略子模块和工作文件
├── README.md              # 本文件
├── references/            # 参考文档
│   └── AgentSkills介绍.md
├── active/                # 当前活跃项目（作为 git submodule）
├── archive/               # 已归档项目（作为 git submodule）
└── templates/             # 项目模板（可选，作为 git submodule）
```

## 版本管理策略

### 子模块管理

每个项目都应该作为独立的 git 子模块添加到 `active/` 或 `archive/` 目录中：

```bash
# 添加新项目作为子模块
cd F:/javis_projects/active
git submodule add <remote-url> my-project
# 或者本地项目
git submodule add /path/to/project my-local-project
```

### 优势

- 每个项目有独立的 git 仓库和历史
- 可以独立更新和提交项目
- 父仓库只追踪子模块的引用（commit hash）
- 克隆时可选地递归克隆子模块

## 创建新项目

### 方法 1：从远程仓库添加

```bash
cd F:/javis_projects/active
git submodule add https://github.com/username/repo.git my-project
```

### 方法 2：本地项目作为子模块

```bash
# 首先在本地初始化项目
cd F:/somewhere/else
mkdir my-new-project
cd my-new-project
git init
# 添加文件并提交...

# 然后添加为子模块
cd F:/javis_projects/active
git submodule add F:/somewhere/else/my-new-project my-new-project
```

### 方法 3：使用模板

```bash
# 复制模板到某处并初始化
cp -r F:/javis_projects/templates/basic F:/somewhere/else/my-project
cd F:/somewhere/else/my-project
git init
git add .
git commit -m "初始提交"

# 添加为子模块
cd F:/javis_projects/active
git submodule add F:/somewhere/else/my-project my-project
```

## 子模块常用命令

```bash
# 更新子模块到最新提交
git submodule update --remote

# 初始化并克隆所有子模块
git submodule update --init --recursive

# 查看子模块状态
git submodule status

# 移除子模块
git submodule deinit my-project
git rm my-project
rm -rf .git/modules/my-project
```

## 归档项目

项目完成后，移动子模块到 `archive/`：

```bash
# 移除 from active
git submodule deinit active/my-project
git rm active/my-project

# 添加到 archive（在 archive 目录中重新添加）
cd archive
git submodule add <url-or-path> my-project
```

## 项目管理规则

1. 每个项目作为独立的 git submodule
2. active/ 下的项目是当前活跃的
3. archive/ 下的项目是已完成的
4. 每个子模块有自己的远程仓库（推荐）
