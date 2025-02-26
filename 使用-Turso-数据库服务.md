Turso 提供了基于 SQLite 扩展的可用于生产环境的云数据库服务，配置、接入简单，免费使用额度也很慷慨。

下面介绍下如何在 BMM 中接入 Turso 数据库服务。

1. 打开 [Turso 官网](https://turso.tech/) ，注册登录账号

2. 点击「Create Group」创建一个群组；地区选项注意选择和你服务器比较近的，这样延迟低一点
<img width="622" alt="image" src="https://github.com/user-attachments/assets/705f3f56-1e46-4922-9707-4ab752824e28" />

3. 创建数据库
<img width="494" alt="image" src="https://github.com/user-attachments/assets/278a723f-222b-4eef-a776-b70869ad9f28" />

4. 在数据库面板创建 Token，在弹窗中使用默认的选项即可，点击「Create Token」
![image](https://github.com/user-attachments/assets/a6d6b6b2-de05-405a-b748-2df91aa6c3db)
<img width="565" alt="image" src="https://github.com/user-attachments/assets/4838b4f4-6e89-4a1f-b9e4-af1a83026fcc" />

5. 保存创建的 Token 和数据库 URL
<img width="585" alt="image" src="https://github.com/user-attachments/assets/a460af44-0aaf-4b46-b4d5-fbd2034e9665" />

6. 设置环境变量文件 `.env` 中的 `DB_DRIVER`、`DB_CONNECTION_URL` 和 `DB_AUTH_TOKEN`
<img width="535" alt="image" src="https://github.com/user-attachments/assets/f0b23824-eb71-4ae5-bde4-0f298c4856b5" />

---

至此，BMM 接入 Turso 的工作就完成了。

使用 `pnpm dev` 即可自动初始化数据库，启动项目。

---

一旦数据库初始化完成，你便可以在 Turso 数据库面板点击「Edit Data」看到你的数据表。

<img width="1176" alt="image" src="https://github.com/user-attachments/assets/79eceea3-84dd-4da4-8559-705ca8e56217" />

此外，你可以在 Turso 中创建多个数据库，以区分不同环境中的数据。

