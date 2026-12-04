VideoSplat GitHub Pages 發布包

此資料夾只含靜態前端，可直接上傳至 GitHub 儲存庫根目錄。
GitHub Settings > Pages > Deploy from a branch，選 main / (root)，儲存。
同時支援 https://帳號.github.io/ 和 https://帳號.github.io/儲存庫名稱/。
請上傳資料夾「裡面的檔案」，包含 assets/、config.js、.nojekyll。

後端仍在自己的 Windows 電腦執行：
  cd C:\Users\GK\Desktop\VideoSplat_showoff
  .venv\Scripts\python.exe main.py

前端透過 config.js 的 apiBaseUrl 連線到固定 ngrok 網址。
電腦、VideoSplat 後端與 ngrok 必須保持執行；GitHub Pages 不會執行 AI 或 GPU。
此包不包含 API 金鑰、ngrok authtoken、模型或角色資料。
更換網址只需編輯 config.js，不必重新建置。
可設定後端 VIDEOSPLAT_PAGES_ORIGIN=https://你的帳號.github.io 限定來源。
