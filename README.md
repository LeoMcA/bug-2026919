# CSS HMR repro — Firefox Responsive Design Mode

https://bugzilla.mozilla.org/show_bug.cgi?id=2026919

```
npm install && npm run dev
```

Change `background` in `app/page.module.css` and save.  
HMR works normally, but sometimes fails when Firefox **Responsive Design Mode** (Ctrl+Shift+M) is active.
