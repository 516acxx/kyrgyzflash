# KyrgyzFlash — GitHub Pages

Публикует `privacy.html` и `support.html` на:

- https://516acxx.github.io/kyrgyzflash/privacy.html
- https://516acxx.github.io/kyrgyzflash/support.html

## Быстрый деплой

1. На GitHub: **New repository** → имя **`kyrgyzflash`** → Public → без README.
2. В терминале из этой папки:

```bash
cd AppStore/github-pages
git init
git add .
git commit -m "Add privacy and support pages for App Store"
git branch -M main
git remote add origin https://github.com/516acxx/kyrgyzflash.git
git push -u origin main
```

3. GitHub → репозиторий **kyrgyzflash** → **Settings → Pages**:
   - Source: **Deploy from a branch**
   - Branch: **main** / **/ (root)**
   - Save

4. Через 1–5 минут открой в браузере URL выше.

Или запусти скрипт: `bash AppStore/scripts/push-github-pages.sh` (после создания репо на GitHub).
