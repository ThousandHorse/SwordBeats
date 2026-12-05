# SwordBeats　コンボを組んで敵を倒せ

タイミング良くコンポを組んで敵のＨＰを減らしていくゲームです。（ターン制）<br>
４体倒すとボスが出現し、ボスを倒すとゲームクリアです。(仮)<br>
現在開発中...

## 戦闘中の攻撃

```mermaid
sequenceDiagram
  actor U as プレイヤー
  participant G as ゲーム
  participant E as 攻撃対象
  U->>G: 左クリックで攻撃
  alt 攻撃できる状態
    G->>G: 攻撃モーションを開始
    opt 攻撃が命中
      G->>E: HPを1減らす
    end
    G->>G: 攻撃終了後に待機
  else 攻撃できない状態
    G->>G: 入力を受け流す
  end
```
