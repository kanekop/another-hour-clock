# **Another Hour — 時計アプリケーション 完全仕様書 v2.5 (Rewind Edition)**

**対象読者**: この仕様書を初めて読む開発者（プロジェクトの予備知識ゼロ前提）

**対象成果物**: 12時間アナログ時計アプリケーション（Web / モバイル / ウェアラブル / Wear OS Watch Face）

**対象モード**: Classic Mode / Wake-Based Mode の **2 モード**

**言語**: 日本語（コードコメント・識別子は英語）

**バージョン**: 2.5（**Another Hour 期間中の「JUMP\! & Rewind（逆回転）」仕様**を完全統合）

## **⭐ コアな約束（The Core Promise）**

**Another Hour は、時間を巻き戻し、自分を取り戻すための1時間です。**

実時間 **23:00 から 24:00 までの 60 分間**は、誰のためでもない、あなた自身の時間です。

この1時間は、社会の歪んだ速度から離れ、針もデジタル表示も「1:00」から「0:00（12:00）」へと\*\*逆回転（Rewind）\*\*しながら、静かに過去へ向かって流れます。

24:00にピッタリ12時位置（0:00）に着地した瞬間、あなたの新しい1日が始まります。

それ以外の時間は、24時間分の体験を詰め込んだ **Designed Period**。時間が少しだけ速く流れます。

## **目次**

1. プロジェクト概要 — Another Hour とは何か  
2. 基本コンセプトと用語  
3. 設計判断: なぜ AH は「1時からの逆回転・12時着地」なのか  
4. Classic Mode 完全仕様  
5. Wake-Based Mode 完全仕様  
6. 12時間アナログ時計の仕様（Rewind 制御）  
7. 計算アルゴリズム（参照実装：TypeScript）  
8. データ構造と状態管理  
9. UI / UX ガイドライン  
10. 設定の永続化  
11. テストケース（検証用マトリクス）  
12. エッジケースと注意事項  
13. 実装チェックリスト  
14. 付録: 用語集

## **1\. プロジェクト概要 — Another Hour とは何か**

### **1.1 哲学**

Another Hour は「時間との関係を再定義する」プラットフォームです。機械的に進む24時間を無批判に共有する現代において、時間の流れ方を個人がデザインできるようにします。

### **1.2 中心的な約束**

実時間 23:00〜24:00 の最後の1時間は、社会の時間から完全に隔離された「Another Hour」です。この時間は正回転ではなく、**「1時間分の時間を巻き戻す」逆回転**として表現されます。

### **1.3 2つのモード**

Another Hour（23:00〜24:00）が「1時から12時へ逆回転する」というルールは両モードで完全に共通です。その手前の時間をどう設計するかで2つのモードを提供します。

|

| **モード** | **1日の起点** | **デザイン期間（正回転・加速）** | **アナザーアワー（逆回転・等速）** |

| **Classic Mode** | 真夜中（00:00） | 00:00 〜 23:00（23実時間） | 23:00 〜 24:00（1実時間） |

| **Wake-Based Mode** | 起床時刻（wakeTime） | 起床 〜 23:00 | 23:00 〜 24:00（1実時間） |

#### **視覚的なタイムライン**

Classic Mode:  
0:00 ━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━ 23:00 ⏪⏪⏪⏪ 24:00  
│                                                         │               │  
│     Designed Period (23 実時間, scale ≈ 1.0435x)         │  Another Hour │  
│     ※ 正回転: 24時間分の体験を23時間に詰め込む             │  1:00➔12:00   │  
└─────────────────────────────────────────────────────────┴───────────────┘

Wake-Based Mode (例: 起床 7:00):  
0:00 ━━━ 7:00 ━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━ 23:00 ⏪⏪⏪⏪ 24:00  
│         │                                          │               │  
│ Night   │ Designed Period (16 実時間, scale ≈ 1.0625x) │  Another Hour │  
│ 1.0x    │ ※ 正回転: 起床〜24:00を16時間に詰め込む      │  1:00➔12:00   │  
└─────────┴──────────────────────────────────────────┴───────────────┘  
          ↑ 起床時刻（ここで実時間と完全同期）

## **2\. 基本コンセプトと用語**

### **2.1 用語定義**

| **用語** | **定義** |

| **Real Time（実時間）** | 通常の時計が示す社会共通の時間。本仕様書では realMinutes（0:00からの経過分数、0〜1439）で表す。 |

| **Designed Time（デザイン時間）** | スケールファクターによって変換された、ユーザーが体験する時間。 |

| **Another Hour（AH）** | **実時間 23:00 〜 24:00 の 60 分間。** 針とデジタル表示が逆回転する。 |

| **Rewind Minutes（リワインド分数）** | AH期間中、1:00（60分）から0:00（0分）に向かって等速で減少していくデザイン時間。 |

| **Scale Factor（スケールファクター）** | Designed Period 中における時間の進み方の倍率。 |

### **2.2 重要な固定値**

const AH\_START\_MINUTES \= 1380;    // 23:00（Another Hour 開始）  
const AH\_DURATION      \= 60;      // Another Hour の長さ（60分）  
const DAY\_MINUTES      \= 1440;    // 1日 \= 24時間 \= 1440分

## **3\. 設計判断: なぜ AH は「1時からの逆回転・12時着地」なのか**

1. **「時間を巻き戻す」という哲学の具現化** Another Hourは単に「余った1時間」ではなく、「社会に消費された自分を過去に向かってサルベージする」時間です。すべての針が物理的に逆回転することで、ユーザーは直感的に「今、特別な時間が流れている」ことを知覚します。  
2. **翌日への完璧なシームレス接続** 23:00に「1:00」の位置へジャンプし、そこから1時間逆回転すると、24:00ちょうどに針は「12:00（0:00）」に戻ってきます。これは翌日の開始位置（0:00）と完全に一致するため、日付が変わる瞬間に針が不自然なジャンプをすることなく、そのまま美しい正回転の新しい1日へと移行できます。

## **4\. Classic Mode 完全仕様**

### **4.1 コンセプト**

0:00 から 23:00 までの 23 実時間で 24 時間分のデザイン時間を正回転で消化し、23:00 になると同時に1時へワープして逆回転を開始するゼロ設定モード。

### **4.2 セグメント定義**

* **Designed Period (00:00 \- 23:00)**: scaleFactor \= 1440 / 1380 ≈ 1.04348（正回転）  
* **Another Hour (23:00 \- 24:00)**: scaleFactor \= 1.0（1:00から0:00へ向かって減少、逆回転）

### **4.3 デザイン時間の計算**

入力: realMinutes (0 〜 1439\)

if (realMinutes \< 1380):  
    \# Designed Period (正回転)  
    designedMinutes \= realMinutes \* (1440 / 1380\)  
    phase \= "Designed"  
else:  
    \# Another Hour (逆回転・カウントダウン)  
    elapsedInAH \= realMinutes \- 1380  
    designedMinutes \= 60 \- elapsedInAH  \# 60分(1:00)から0分(0:00)へ減少  
    phase \= "Another Hour"

#### **主要時点での検算（Classic）**

| **Real Time** | **Real Minutes** | **Phase** | **Designed Minutes** | **デジタル表示** | **アナログ針位置の概念** |

| 00:00 | 0 | Designed | 0.0 | 00:00 | 12:00 位置（正回転開始） |

| 12:00 | 720 | Designed | 751.3 | 12:31 | 12:31 位置（やや進んでいる） |

| 22:59:59 | 1379.98 | Designed | 1439.9 | 23:59 | ほぼ12:00直前（1日分の終了） |

| **23:00:00** | 1380.0 | AH 開始 | 60.0 | 01:00 | **1:00 位置にワープ** |

| 23:30:00 | 1410.0 | AH 中盤 | 30.0 | 00:30 | 12:30 位置（逆回転中） |

| **24:00:00** | 1440.0 | AH 終了 | 0.0 | 00:00 | **12:00 位置にピッタリ着地** |

## **5\. Wake-Based Mode 完全仕様**

### **5.1 コンセプト**

起床時刻（wakeTime）において社会の実時間と完全に同期し、そこから 23:00 までを加速（正回転）。23:00 になると同時に Classic と共通の「1時からの逆回転」に突入するモード。

### **5.2 パラメータ**

* wakeTime: "00:00" 〜 "22:59"（デフォルト "07:00"）。分数換算を wakeMinutes とする。

### **5.3 セグメント定義**

* **Night (00:00 \- 起床)**: scaleFactor \= 1.0（実時間と完全一致、正回転）  
* **Designed Period (起床 \- 23:00)**: scaleFactor \= (1440 \- wakeMinutes) / (1380 \- wakeMinutes)（正回転）  
* **Another Hour (23:00 \- 24:00)**: scaleFactor \= 1.0（1:00から0:00へ減少、逆回転）

### **5.4 デザイン時間の計算**

入力: realMinutes, wakeMinutes

if (realMinutes \< wakeMinutes):  
    \# Night フェーズ  
    designedMinutes \= realMinutes  
    phase \= "Night"  
elif (realMinutes \< 1380):  
    \# Designed Period (正回転)  
    elapsedSinceWake \= realMinutes \- wakeMinutes  
    scaleFactor \= (1440 \- wakeMinutes) / (1380 \- wakeMinutes)  
    designedMinutes \= wakeMinutes \+ (elapsedSinceWake \* scaleFactor)  
    phase \= "Designed"  
else:  
    \# Another Hour (逆回転)  
    elapsedInAH \= realMinutes \- 1380  
    designedMinutes \= 60 \- elapsedInAH  \# 1:00から0:00へ減少  
    phase \= "Another Hour"

## **6\. 12時間アナログ時計の仕様（Rewind 制御）**

### **6.1 角度計算の厳密な定義**

アナログ時計の針の角度（12時位置 \= 0度、時計回り正）は、フェーズによって回転方向が完全に反転します。

#### **1\. Designed Period / Night 期間（正回転）**

通常の12時間時計の進み方です。

const minutesIn12h \= designedMinutes % 720;  
hourAngle   \= (minutesIn12h / 60\) \* 30; // 1時間 \= 30度  
minuteAngle \= (minutesIn12h % 60\) \* 6;  // 1分 \= 6度  
secondAngle \= (realSeconds \+ realMilliseconds / 1000\) \* 6; // 滑らかな正回転

#### **2\. Another Hour 期間（逆回転 / Rewind）**

この期間、designedMinutes は 60（1:00）から 0（0:00）へ向かって減少します。 針の動く方向を**反時計回り**にするため、計算式は以下のようになります。

// designedMinutes は 60 → 0 へ減少する  
hourAngle   \= (designedMinutes / 60\) \* 30; // 23:00に30度(1時)、24:00に0度(12時)へ減少  
minuteAngle \= (designedMinutes % 60\) \* 6;  // 23:00に0度、反時計回りに回転して24:00に0度に戻る

// 秒針も実時間に同期して逆回転させる（滑らかな逆回転）  
const realSecondsFraction \= realSeconds \+ realMilliseconds / 1000;  
secondAngle \= 360 \- (realSecondsFraction \* 6);

### **6.2 針のワープ（JUMP\!）時のUI処理**

23:00:00に針のモードが切り替わる瞬間、CSSの transition が有効になっていると、針が文字盤を激しくぐるぐると回ってワープしてしまいます。これを防ぐため、**23:00:00の前後1秒間、あるいはフェーズ切り替えの瞬間は針のCSS transitionスタイルを強制的に none に変更する**実装を必須とします。

## **7\. 計算アルゴリズム（参照実装：TypeScript）**

このロジックは、共有された完成版HTMLの計算エンジンと完全に互換性があります。

// \======== グローバル定数 \========  
const AH\_START\_MINUTES \= 1380;    // 23:00  
const AH\_DURATION      \= 60;      // 60分  
const DAY\_MINUTES      \= 1440;    // 24時間

interface TimeResult {  
  scaledMinutes: number;   // デジタル表示・アナログ計算用分数  
  phase: 'night' | 'compressed' | 'another-hour';  
  isAH: boolean;  
  ahRemainingMinutes: number | null;  
}

interface ClockAngles {  
  hourAngle: number;  
  minuteAngle: number;  
  secondAngle: number;  
}

/\*\*  
 \* 実時間からAnother Hourのコアデータを計算する  
 \*/  
function calculateTime(now: Date, mode: 'classic' | 'wake-based', wakeTimeStr \= "07:00"): TimeResult {  
  const realMinutes \= now.getHours() \* 60   
                    \+ now.getMinutes()   
                    \+ now.getSeconds() / 60   
                    \+ now.getMilliseconds() / 60000;

  // 1\. Another Hour 期間 (両モード共通)  
  if (realMinutes \>= AH\_START\_MINUTES) {  
    const elapsedInAH \= realMinutes \- AH\_START\_MINUTES;  
    return {  
      scaledMinutes: AH\_DURATION \- elapsedInAH, // 60 から 0 へ減少 (01:00 ➔ 00:00)  
      phase: 'another-hour',  
      isAH: true,  
      ahRemainingMinutes: AH\_DURATION \- elapsedInAH  
    };  
  }

  // 2\. Classic Mode  
  if (mode \=== 'classic') {  
    const scaleFactor \= DAY\_MINUTES / AH\_START\_MINUTES;  
    return {  
      scaledMinutes: realMinutes \* scaleFactor,  
      phase: 'compressed',  
      isAH: false,  
      ahRemainingMinutes: null  
    };  
  }   
    
  // 3\. Wake-Based Mode  
  else {  
    const \[wH, wM\] \= wakeTimeStr.split(':').map(Number);  
    const wakeMinutes \= wH \* 60 \+ wM;

    if (realMinutes \< wakeMinutes) {  
      return {  
        scaledMinutes: realMinutes, // 起床前は実時間と完全一致  
        phase: 'night',  
        isAH: false,  
        ahRemainingMinutes: null  
      };  
    } else {  
      const N \= DAY\_MINUTES \- wakeMinutes;  
      const M \= AH\_START\_MINUTES \- wakeMinutes;  
      const scaleFactor \= N / M;  
      const elapsedSinceWake \= realMinutes \- wakeMinutes;  
        
      return {  
        scaledMinutes: wakeMinutes \+ (elapsedSinceWake \* scaleFactor),  
        phase: 'compressed',  
        isAH: false,  
        ahRemainingMinutes: null  
      };  
    }  
  }  
}

/\*\*  
 \* 計算された分数から針の角度を割り出す（Rewind対応）  
 \*/  
function calculateAngles(timeResult: TimeResult, now: Date): ClockAngles {  
  const sm \= timeResult.scaledMinutes;  
  const realSecondsFraction \= now.getSeconds() \+ now.getMilliseconds() / 1000;

  if (timeResult.isAH) {  
    // 【Rewind 仕様】反時計回りの制御  
    // sm は 60 から 0 へ向かって減っていく  
    const hourAngle   \= (sm / 60\) \* 30; // 30度(1時)から0度(12時)へ減少  
    const minuteAngle \= (sm % 60\) \* 6;  // 0分から逆回転  
    const secondAngle \= 360 \- (realSecondsFraction \* 6); // 秒針も逆回転

    return { hourAngle, minuteAngle, secondAngle };  
  } else {  
    // 【通常・加速仕様】正回転の制御  
    const m12 \= ((sm % 720\) \+ 720\) % 720;  
    const h12 \= Math.floor(m12 / 60);  
    const m60 \= m12 % 60;

    return {  
      hourAngle:   (h12 \+ m60 / 60\) \* 30,  
      minuteAngle: m60 \* 6,  
      secondAngle: realSecondsFraction \* 6 // 通常の滑らかな正回転  
    };  
  }  
}

## **8\. データ構造と状態管理**

（※永続化のためのJSONスキーマ、および状態遷移は変更ありません。v2.1の仕様をそのまま引き継ぎます。）

## **9\. UI / UX ガイドライン**

### **9.1 デジタル時計の表示規則**

* **Designed / Night 期間**: 通常通り HH:MM を進める（例: 14:32）。  
* **Another Hour 期間**: scaledMinutes（60から0へ減少する値）をそのまま時間・分として表示する。  
  * 23:00:00 ➔ **01:00** と大きく表示される。  
  * 23:30:00 ➔ **00:30** と表示される。  
  * 23:59:59 ➔ **00:00** となり、24:00の瞬間に翌日の 00:00（正回転）に切り替わる。  
* **補助テキスト（subtext）**:  
  * AH中は Ends in 42:15（残り分数：秒数）のカウントダウンを赤文字等で強調し、パルス（点滅）アニメーションをさせることで、「巻き戻し状態」の緊迫感と贅沢さを演出する。

## **11\. テストケース（Rewind 検証マトリクス）**

### **11.1 Classic Mode のリワインドテスト**

#### **TC-C-RD-01: AH突入の瞬間（ワープの検証）**

* **入力**: realMinutes \= 1380.0 (23:00:00)  
* **期待される結果**:  
  * phase \= 'another-hour', isAH \= true  
  * scaledMinutes \= 60.0  
  * デジタル表示 \= **01:00**  
  * 針の角度 \= hourAngle \= 30.0° (1時位置), minuteAngle \= 0.0° (12時位置)

#### **TC-C-RD-02: AHのちょうど半分**

* **入力**: realMinutes \= 1410.0 (23:30:00)  
* **期待される結果**:  
  * scaledMinutes \= 30.0  
  * デジタル表示 \= **00:30**  
  * 針の角度 \= hourAngle \= 15.0° (12時と1時のジャスト中間), minuteAngle \= 180.0° (6時位置)

#### **TC-C-RD-03: 日付が変わる直前（着地の検証）**

* **入力**: realMinutes \= 1439.99 (23:59:59)  
* **期待される結果**:  
  * scaledMinutes ≈ 0.0  
  * デジタル表示 \= **00:00**  
  * 針の角度 \= hourAngle ≈ 0.0°, minuteAngle ≈ 0.0°（完全に12時の位置に戻ってくる）

## **13\. 実装チェックリスト（Rewind 対応版）**

* ![][image1]23:00になった瞬間、デジタル表示が 01:00 になるか  
* ![][image1]23:00になった瞬間、アナログの時針が「1時」、分針が「12時」の位置にパッとワープするか  
* ![][image1]ワープの瞬間、針がぐるぐると余計に回転するCSSバグが発生していないか（transitionのスイッチングがなされているか）  
* ![][image1]23:00〜24:00の間、時針・分針・秒針がすべて通常とは「逆方向（反時計回り）」に動いているか  
* ![][image1]24:00ちょうど（日付変更の瞬間）に、すべての針が寸分の狂いもなく12時（0度）の位置で着地し、そのまま翌日の正回転に引き継がれるか  
* ![][image1]常時表示モード（Ambient Mode）中も、1分に1回、分針が「逆向き」にカチッと正しく進む（戻る）か

## **改訂履歴**

| **バージョン** | **日付** | **内容** |

| 2.5 | 2026-05-23 | **JUMP\! & Rewind（逆回転）仕様の完全統合**。Another Hour期間中の針の動きを反時計回りに変更。デジタル表示を 01:00 から 00:00 へのカウントダウンに統一。テストケースを全面刷新。 |

| 2.1 | 2026-05-12 | Another Hour の長さを60分固定に確定。設計判断の章を新設。 |

[image1]: <data:image/png;base64,iVBORw0KGgoAAAANSUhEUgAAAmwAAAAUCAYAAAAwe2GgAAAAR0lEQVR4Xu3BMQEAAADCoPVPbQlPoAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAP4GwdQAAZuLbQIAAAAASUVORK5CYII=>