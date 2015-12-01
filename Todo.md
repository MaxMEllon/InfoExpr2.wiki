- [x] sample Done
- [ ] sample ToDo

- - -

# TODO
- [ ] スマッシュショットの実装(任意)
- [ ] Menu画面の実装(必須)
- [ ] {tsujiken} Barのバリエーションの増加(必須)
- [ ] ~~{tsujiken} Barのスレッドによる滑らかな移動の実装(任意)~~
- [ ] ~~{tsujiken} Barの動きに合わせたBallの加速度の増加(任意)~~
- [ ] {ker2357} Ballのバリエーションの増加(必須)
  - [ ] 粘着(任意)
  - [ ] 跳ね返り方をランダム(任意)
- [ ] {joniyjoniy}Itemの実装(必須)
  - [ ] {joniyjoniy}Itemの発動(必須)
  - [ ] {joniyjoniy}Itemのバリエーション(任意)
- [ ] ステージの実装(任意)
  - ex. 1つのステージに複数のフィールド(任意)
- [ ] 敵キャラの実装(任意)
- [ ] ブロック・ライフ制実装 1
  - [ ] 中央にブロック実装(任意)
  - [ ] 壊した数でスコア獲得(任意)
  - [ ] プレイヤーのライフの実装(任意)
- [ ] リプレイの実装(任意)
- [ ] {tsujiken} menu画面の作成
- [ ] Item機能
  - [ ] ItemBoxを中央に固定
  - [ ] ItemBoxにBallを当てて壊すことでItemが出てくる
  - [ ] Itemは両側(両方のプレイヤーに向かって)出る
  - [ ] ItemはS字に出てきて、バーで受け止めることでItemを取得できる
  - [ ] Itemの効果
    - [ ] Ballの変更
    - [ ] Barの変更
    - [ ] Lifeの増減
    - [ ] 他検討
- [ ] Score制(こっちは時間があれば)
  - [ ] Barでballを跳ね返すことでScore増加
  - [ ] 跳ね返り損ねるとScore減少
  - [ ] ItemにScore増加効果のものを作る
  - [ ] 制限時間が終わった時のScoreで勝敗決定
- [ ] Life&Score制(時間があれば)
  - [ ] Lifeが無くなると終了
  - [ ] 基本的にScore制
  - [ ] バトル終了時にLifeが残っている方のLife数をScoreに変換する

# DONE

- [x] {tsujiken} htmlページの作成
- [x] {joniyjoniy}Pause機能の実装(任意)
- [x] {mille} フィールドのバリデーション追加(背景)(任意)
- [x] {joniyjoniy} BGMの実装(必須)
- [x] {mile} 跳ね返り時の効果音
- [x] Gitterへの招待
- [x] Slackへの招待
- Ballのバリエーション
  - [x] {ker2357} 重力(必須)
  - [x] {ker2357} 高速(必須)
- Barのバリエーション
  - [x] {tsujiken} 高速で短いバー
  - [x] {tsujiken} 低速で長いバー
- [x] {mille}エンディングの実装
- [x] {joniyjoniy, tsujiken} とりあえずのライフ実装
- [x] Life制(こっちをデフォルトに)
  - [x] 最大Lifeを5に設定(仮)
  - ~~[x] Life増加アイテムを取っても最大Life以上にはならない~~
  - [x] Lifeが先に無くなったほうが負け
  - ~~[x] debugモードはLife制が無く、ずっとプレイできる(?)~~
- [x] BongPanelに当たり判定メソッド追加

# Bug

- none

# Fixed

- [x] {tsujiken} [#14](../issues/14) ボールの消失
- [x] {joniy} [#15](../issues/15) BGM、効果音追加がならない