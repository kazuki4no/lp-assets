# lp-assets — LP制作用 社内画像ライブラリ

LP制作用のAI生成画像ライブラリ（30業種×10枚＝300枚）。カタログ・解説書とセットで運用する。

## URL規則

```
https://kazuki4no.github.io/lp-assets/{業種コード}/{ファイル名}
```

例: `https://kazuki4no.github.io/lp-assets/beauty/beauty-fv-light-01.jpg`

## ファイル名規則

`{業種コード}-{種類}-{トーン}-{連番}.jpg`

- `fv-light` = FV用・明るいトーン（被写体右・左に文字用余白）
- `fv-dark` = FV用・ダークトーン（同上）
- `sub` = サブ画像（中間セクション用）
- `staff` = スタッフ・働く風景（採用LP用）

## 注意

- 元画像はMidjourney製PNG。ここに置いてあるのはWeb用に軽量化したJPG（quality 82・約40MB）
- 画像内の人物・店舗はすべてAI生成の架空のもの。実績写真・症例写真・実在スタッフとしての使用は禁止
- 社内LP制作専用。再配布・素材としての譲渡は禁止
- ファイル名は管理台帳と紐付いているため変更しない
- 2026-07-27: 納品時の `yoga-staff-05` はカタログに合わせ `yoga-staff-02` として収録
