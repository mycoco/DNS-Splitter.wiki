Welcome to the DNS-Splitter wiki!

什么是dns-splitter:
dns-splitter是一个代理工具,对请求代理实现分流上网功能.

dns-splitter实现的功能:
1. 设置域名IP映射关系-跳过DNS解析过程.
2. 匹配域名后选择指定DNS解析.
3. 匹配域名后选择指定DoH解析.
4. 匹配域名或ip后选择指定http(s)代理.
5. 匹配域名后使用系统DNS解析.
6. 匹配域名后选择黑名单模式(丢弃请求),比如屏蔽广告域名的请求.

[功能展示](https://private-user-images.githubusercontent.com/13087155/428879033-2fe00e21-62d2-4025-be93-2706dddf4e09.png?jwt=eyJhbGciOiJIUzI1NiIsInR5cCI6IkpXVCJ9.eyJpc3MiOiJnaXRodWIuY29tIiwiYXVkIjoicmF3LmdpdGh1YnVzZXJjb250ZW50LmNvbSIsImtleSI6ImtleTUiLCJleHAiOjE3NDQ2MDUzMTcsIm5iZiI6MTc0NDYwNTAxNywicGF0aCI6Ii8xMzA4NzE1NS80Mjg4NzkwMzMtMmZlMDBlMjEtNjJkMi00MDI1LWJlOTMtMjcwNmRkZGY0ZTA5LnBuZz9YLUFtei1BbGdvcml0aG09QVdTNC1ITUFDLVNIQTI1NiZYLUFtei1DcmVkZW50aWFsPUFLSUFWQ09EWUxTQTUzUFFLNFpBJTJGMjAyNTA0MTQlMkZ1cy1lYXN0LTElMkZzMyUyRmF3czRfcmVxdWVzdCZYLUFtei1EYXRlPTIwMjUwNDE0VDA0MzAxN1omWC1BbXotRXhwaXJlcz0zMDAmWC1BbXotU2lnbmF0dXJlPWYzOGRjMGM1ZWNlMTVhYjQzZWU0NGNlMjAyNjYzY2UyYTk1NTQ3ZGQyNmQ0NTUxYjQ1OGI2Yzc4ZDMxNDAyZjUmWC1BbXotU2lnbmVkSGVhZGVycz1ob3N0In0.PsfhtaWLauD_UB5RV62kee-_1kKArJb8M6A9sY-Cuxg)

亮点:
1. 可以添加多个分流方案.
2. 分流方案可以设置ip映射关系,支持模糊匹配模式.
3. 分流方案可以根据规则设置DNS,DoH解析,Http(s)代理,或使用操作系统解析,或丢弃请求.
4. 使用多分流方案可实现单域名映射多环境场景.
  一个域名同时是测试/预发布/生产环境,但是对应的真实ip地址不同,可通过多分流方案进行同时访问.
5. 规则可设置优先级.

搜索关键词:
1. 域名ip映射
2. DNS分流器.
3. DNS分流工具.
4. 分流上网.
5. https代理.

备注：
1. 可以解决switchhosts一个域名无法对应多ip场景
2. 可以解决切换操作系统dns之后浏览器dns存在缓存
3. 配合浏览器代理插件SplitterOmega更方便




