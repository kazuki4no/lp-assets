# lp-assets — LP制作用 社内画像ライブラリ

LP制作用のAI生成画像ライブラリ（48業種・計484枚）。カタログ・解説書とセットで運用する。

- 2026-07-27: 30業種300枚で公開
- 2026-08-20: 13業種130枚を追加（agri/logistics/factory/homecare/demolition/electric/garden/security/trading/ranch/sports/jinzai/drone）→43業種430枚
- 2026-08-23: 商品カテゴリ5業種49枚＋agri追加4枚（agri-sub-05〜08）を追加（sweets/bakery/sake/apparel/ecfood）→48業種483枚
- 2026-08-24: `sweets-staff-01` を追納で追加＋低解像度だった14枚を高解像度版へ差し替え（同ファイル名・**別カットの再生成**）→48業種484枚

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

- 元画像はMidjourney製PNG。ここに置いてあるのはWeb用に軽量化したJPG（quality 82）
- 基本は業種あたり10枚（fv-light×2／fv-dark×2／sub×4／staff×2）。例外＝agriは14枚（sub-05〜08を追加）
- ⚠️`apparel-staff-01`・`apparel-staff-02` のみ768×512（規定は1536×1024）。2026-08-24の差し替えに含まれなかったため未対応
- 商品カテゴリ5業種の瓶・箱・パッケージは意図的に「無地（unlabeled）」。ラベル入りが要る案件はクライアント実物写真を使う
- 画像内の人物・店舗はすべてAI生成の架空のもの。実績写真・症例写真・実在スタッフとしての使用は禁止
- 社内LP制作専用。再配布・素材としての譲渡は禁止
- ファイル名は管理台帳と紐付いているため変更しない
- 2026-07-27: 納品時の `yoga-staff-05` はカタログに合わせ `yoga-staff-02` として収録
