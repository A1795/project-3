# 项目三：个人博客 —— Django 项目配置包（五个 Python 文件）说明

这五个文件位于 `Blog/Blog/` 目录，由 `django-admin startproject Blog` 生成，构成 Django 项目 `Blog` 的配置包。它们与 `Blog/manage.py`、`Blog/blogs/` 应用配合，实现「个人博客」作业：公开首页、登录发布、仅作者可编辑。

---

## 一、五个文件及作用

| 文件 | 作用 |
|---|---|
| `__init__.py` | 包标记文件，使 `Blog` 目录成为 Python 包，可被 `import Blog` 导入 |
| `settings.py` | 项目全局配置：应用注册、数据库、模板、中间件、时区、登录跳转等 |
| `urls.py` | 根路由表：把 URL 映射到 `blogs.views` 的视图及 Django 登录/登出视图 |
| `asgi.py` | ASGI 入口：为异步服务器提供 `application` 对象 |
| `wsgi.py` | WSGI 入口：为同步服务器（`runserver`、Gunicorn 等）提供 `application` 对象 |

---

## 二、逐个文件说明

### 1. `__init__.py`

空文件。Python 3 中虽然支持命名空间包，但 Django 项目保留该文件以明确标识 `Blog` 是一个包，`Blog.settings`、`Blog.urls` 才能被正确导入。

### 2. `settings.py` —— 项目核心配置

- `BASE_DIR`：项目根目录（`Blog/`），用于定位数据库文件 `db.sqlite3`。
- `SECRET_KEY`：本地开发用密钥；正式部署时应改为环境变量管理。
- `DEBUG = True`、`ALLOWED_HOSTS = []`：开发模式配置。
- `INSTALLED_APPS`：注册 Django 内置应用（admin、auth、contenttypes、sessions、messages、staticfiles）以及自建应用 `blogs`。**只有加入 `blogs`，模型迁移和模板才能生效。**
- `MIDDLEWARE`：包含会话、CSRF、身份认证、消息等中间件，是登录状态与表单安全的基础。
- `ROOT_URLCONF = "Blog.urls"`：指定根路由模块。
- `TEMPLATES`：`APP_DIRS = True`，让 Django 自动到 `blogs/templates/blogs/` 查找模板。
- `DATABASES`：使用 SQLite，数据库路径为 `BASE_DIR / "db.sqlite3"`。
- `AUTH_PASSWORD_VALIDATORS`：密码强度校验规则。
- `LANGUAGE_CODE = "en-us"`、`TIME_ZONE = "Asia/Shanghai"`、`USE_TZ = True`：界面语言与本地时区，使首页显示的 `date_added` 为本地时间。
- `LOGIN_URL = "login"`：`@login_required` 未登录时自动跳转的路由名。
- `LOGIN_REDIRECT_URL = "home"`：登录成功后回首页。
- `LOGOUT_REDIRECT_URL = "home"`：登出后回首页。

### 3. `urls.py` —— 路由配置

从 `blogs` 应用导入 `views`，配合 Django 内置认证视图，定义全部访问入口：

| URL | 视图 | 访问规则 |
|---|---|---|
| `admin/` | `admin.site.urls` | 超级用户，用于添加两篇示例文章与账号 |
| 空路径 `""` | `views.home` | 公开：自我介绍 + 按日期排序的全部文章 |
| `posts/new/` | `views.new_post` | 需登录，保存时设置 `owner = request.user` |
| `posts/<int:pk>/edit/` | `views.edit_post` | 需登录 + 编辑前校验 `post.owner == request.user` |
| `accounts/login/` | `LoginView` | 公开，使用模板 `blogs/login.html` |
| `accounts/logout/` | `LogoutView` | POST 提交后登出（Django 5+ 不支持 GET 登出） |

其中 `""`、`"posts/new/"`、`"posts/<int:pk>/edit/"` 分别命名为 `home`、`new_post`、`edit_post`，供模板中的 `{% url %}` 和视图中的 `redirect()` 使用。

### 4. `asgi.py` —— 异步服务入口

设置环境变量 `DJANGO_SETTINGS_MODULE = "Blog.settings"`，调用 `get_asgi_application()` 生成 `application` 对象，供 Uvicorn、Daphne 等 ASGI 服务器运行本项目。本地开发使用 `runserver` 时通常不直接用到它，但它是标准 Django 项目配置的一部分。

### 5. `wsgi.py` —— 同步服务入口

同样设置 `DJANGO_SETTINGS_MODULE`，调用 `get_wsgi_application()` 生成 `application` 对象。`python manage.py runserver` 及 Gunicorn 等 WSGI 服务器通过它加载项目配置并启动服务。

---

## 三、与作业功能的关系

这五个文件本身不直接写文章业务逻辑（业务在 `Blog/blogs/` 的 `models.py`、`forms.py`、`views.py`、`admin.py` 中），但负责把整个项目「装配」起来：

1. `settings.py` 注册 `blogs` 应用、配置 SQLite 数据库、设置 `LOGIN_URL` 与时区；
2. `urls.py` 把首页、新增、编辑、登录、登出、后台六个入口接到对应视图；
3. `wsgi.py` / `asgi.py` 让服务器能加载 `Blog.settings` 并运行；
4. `__init__.py` 保证上述模块可被正常导入。

---

## 四、本地运行方法

把这五个文件放在 `Blog/Blog/` 下，并保证 `Blog/manage.py` 与 `Blog/blogs/` 应用齐全，然后执行：

```bash
pip install -r requirements.txt      # Django==6.1.4，Python 3.10+
cd Blog
python manage.py migrate             # 建表，生成 db.sqlite3
python manage.py createsuperuser     # 创建超级用户
python manage.py runserver           # 启动开发服务器
```

访问 `http://127.0.0.1:8000/` 查看公开首页，访问 `http://127.0.0.1:8000/admin/` 添加两篇短文并创建 `Mina`、`Kai` 两个账号，按作业第 4 页验证四条权限规则。
