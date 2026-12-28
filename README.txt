Palabra Snap V1.0
将全部文件上传至 GitHub Pages 仓库根目录，启用 Pages，安卓 Chrome 打开 HTTPS 页面并选择安装应用或添加到主屏幕。
AI 接口尚未提供：设置中的 URL 必须指向支持 CORS 的自有服务端代理，POST JSON {image: data URL, level: A1}，返回 JSON {word, meaning, example, phrases}，均为字符串。API 密钥应保留在服务端，不要放在网页。未配置时可手动填写。
抠图为边缘相近颜色去除，不是 AI 分割。收藏保存在浏览器 IndexedDB，清除站点数据会删除收藏。未在真实安卓设备上测试。
