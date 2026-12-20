# 签到助手更新源

本仓库托管签到助手的更新清单与安装包。

- 更新清单：[latest.json](https://raw.githubusercontent.com/yanghu5604/qiandao-updates/main/latest.json)
- App 内「设置更新源」填入上面的 latest.json 地址即可联网检查更新。

## 清单格式
```json
{
  "versionCode": 5,
  "versionName": "1.4",
  "apkUrl": "https://raw.githubusercontent.com/yanghu5604/qiandao-updates/main/qiandao-1.4.apk",
  "notes": "更新说明",
  "sha256": "...",
  "size": 232043
}
```

每次构建后由 `tools/publish_update.py` 自动生成本地清单。
