# Another Hour — 時計アプリケーション 完全仕様書 v2.4

> **対象読者**: この仕様書を初めて読む開発者（プロジェクトの予備知識ゼロ前提）
> **対象成果物**: 12時間アナログ時計アプリケーション（Web / モバイル / ウェアラブル いずれも実装可能）
> **対象モード**: Classic Mode のみ（単一モード）
> **言語**: 日本語（コードコメント・識別子は英語）
> **バージョン**: 2.4

---

## ⭐ コアな約束（The Core Promise）

> **Another Hour は、常に1日の最後の1時間です。**
>
> 実時間 **23:00 から 24:00 までの 60 分間**は、いつも、誰のためでもなく、あなた自身の時間です。
> この1時間は通常の速さで流れます。何にも追われません。
>
> それ以外の時間（00:00〜23:00 の 23 実時間）は、**24時間分の体験を 23時間に圧縮した時間**（Compressed Period）です。
> 時計は実時間より約 4.35% 速く進みます。

このプロダクトの設計判断はすべて、この約束を守るためにあります。

---

## 目次

1. [プロジェクト概要 — Another Hour とは何か](#1-プロジェクト概要--another-hour-とは何か)
2. [基本コンセプトと用語](#2-基本コンセプトと用語)
3. [設計判断 — なぜこの形なのか](#3-設計判断--なぜこの形なのか)
4. [完全仕様 — Classic Mode](#4-完全仕様--classic-mode)
5. [12時間アナログ時計の仕様](#5-12時間アナログ時計の仕様)
6. [計算アルゴリズム（疑似コード / TypeScript）](#6-計算アルゴリズム疑似コードtypescript)
7. [データ構造と状態管理](#7-データ構造と状態管理)
8. [UI / UX ガイドライン](#8-ui--ux-ガイドライン)
9. [設定の永続化](#9-設定の永続化)
10. [テストケース](#10-テストケース)
11. [エッジケースと注意事項](#11-エッジケースと注意事項)
12. [実装チェックリスト](#12-実装チェックリスト)
13. [付録 — 用語集](#13-付録--用語集)

---

## 1. プロジェクト概要 — Another Hour とは何か

### 1.1 哲学

**Another Hour** は「時間との関係を再定義する」プラットフォームです。
私たちは、深夜0時に勝手に切り替わる機械的な24時間を、無批判に共有して生きています。
しかし時間は本来、社会と個人が共同でデザインできるはずのものです。

Another Hour は、24時間という社会的な枠組みは保ちつつ、その**内部の流れ方を再設計**します。

### 1.2 中心的な約束

**「1日の最後の1時間は、あなたのもの。それ以外の時間は、ほんの少し速く流れる」**

これは設定項目ではなく、Another Hour プロダクトの**定義**そのものです。
ユーザーが変更することはできません。

(なぜそうしたかの設計判断は [第 3 章](#3-設計判断--なぜこの形なのか) を参照)

### 1.3 1日の構造

```
0:00 ━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━ 23:00 ━━━ 24:00
│                                                         │       │
│     Compressed Period (23 実時間, scale ≈ 1.0435x)         │  AH   │
│     ※ 24 概念時間を 23 実時間に詰め込む                    │ 1.0x  │
└─────────────────────────────────────────────────────────┴───────┘
```

- **Compressed Period（00:00〜23:00）**: 24時間分の体験を23実時間に詰め込んで進める時間。スケールファクター ≈ 1.0435。
- **Another Hour（23:00〜24:00）**: 通常の速さで流れる、ユーザーのための1時間。

これだけ。設定項目はありません。

---

## 2. 基本コンセプトと用語

### 2.1 用語定義（必読）

| 用語 | 定義 |
|---|---|
| **Real Time（実時間 / リアルタイム）** | 通常の時計が示す、社会で共有されている時間。本仕様書では `realMinutes`（0:00 からの経過分数、0〜1439）で表す。 |
| **Compressed Time（圧縮時間）** | スケールファクターを掛けて変換された、ユーザーが体験する時間。アナログ時計の針はこれを指す。実装内部では `scaledMinutes` と呼ぶ。 |
| **Compressed Period（圧縮期間）** | 実時間 00:00 〜 23:00 の間の、スケール ≈ 1.0435 で時間が流れる期間。 |
| **Another Hour（AH）** | **常に実時間 23:00 〜 24:00 の 60 分間。** スケール = 1.0。固定。 |
| **Scale Factor（スケールファクター）** | Compressed Period 中における「圧縮時間が実時間より何倍速く進むか」を表す係数。常に 24/23 ≈ 1.0435。 |
| **Phase（フェーズ）** | 内部状態を表す識別子（`'compressed'` / `'another-hour'`）。UI には通常表示しない（[第 8 章](#8-ui--ux-ガイドライン) 参照）。 |

### 2.2 重要な固定値

本仕様書の根幹となる**変更不可の定数**：

```
AH_START_MINUTES = 1380    // 23:00（Another Hour の開始時刻）
AH_DURATION      = 60      // Another Hour の長さ（分）
DAY_MINUTES      = 1440    // 1日 = 24時間 = 1440分
SCALE_FACTOR     = 24 / 23 // ≈ 1.04348
```

**これらの値は、いかなる設定 UI にも露出させません。** ハードコードされた定数です。

### 2.3 時間の単位

本仕様書内ではすべての時間を **0:00 からの経過分数（0 〜 1440）** で扱います。
これは時刻を扱うバグを最も減らす表現です。

```
00:00 →    0 分
07:00 →  420 分
12:00 →  720 分
23:00 → 1380 分   ← AH 開始
24:00 → 1440 分   ← AH 終了
```

---

## 3. 設計判断 — なぜこの形なのか

このセクションは、将来の実装者・コントリビューターが、これらの設計判断の理由を理解できるようにするための記録です。
Another Hour の初期構想では、もっと多くの設定可能項目（Another Hour の長さ、夜と朝の AH 分割など）が検討されていました。それらをすべて**意図的に削除**し、現在の単一仕様に到達しました。

### 3.1 なぜ Another Hour は「60 分」で固定なのか

1. **コンセプトの純度を保つため**
   「Another Hour」と名前が付いている以上、これが 30 分や 3 時間に可変であってはいけません。名前が嘘になります。

2. **新規ユーザーへの認知負荷を最小化するため**
   新しい概念を提示するときの最大の罪は「複雑」ではなく「焦点が定まっていない」こと。設定可能項目を増やすほど、ユーザーは「では正しい値は何なのか？」を考えさせられ、新しい概念そのものの理解に使えるはずの認知容量が削られます。

3. **10 秒で説明できるプロダクトにするため**
   「1日の最後の1時間はあなたの時間で、それ以外は少し速く流れる」 — これが10秒で成立する説明です。Another Hour の長さが可変だと、この説明には常に「※長さは設定で変えられます」が付き、説明の鋭さが失われます。

4. **「あとから足す」のはいつでもできるが、「あとから外す」のは不可能だから**
   非対称な賭けにおいて、リスクの少ない側を選びます。

### 3.2 なぜ Scale Factor が ≈ 1.04 という「ほぼ通常」の値なのか

これは意図的な選択です。Scale Factor を 1.5 や 2.0 にすると、確かに「時間が速く流れる」ことを強く体感できます。しかし：

- 日常的に使い続けるには負担が大きすぎる
- 待ち合わせや約束など、社会的なやり取りで混乱を生む
- 「時間の歪み」が目立ちすぎて、ツールとしての実用性が損なわれる

1.0435x という値は、**人間が違和感なく許容できるギリギリの速さ**で、しかも「最後の1時間が AH である」という構造を成立させる必然的な値です。23 実時間で 24 概念時間を進めれば、自動的にこの値になります。

### 3.3 将来的な拡張について

将来、ユーザー数とプロダクト理解が十分に成熟した段階で、上級者向けの別モード（例: `Custom Mode` / `Pro Mode`）を提供する余地は残しておきます。
ただし、その場合も：

- メインのプロダクトメッセージは「1日の最後の1時間はあなたのもの」で統一する
- Classic Mode の動作は本仕様書通り、変更不可

---

## 4. 完全仕様 — Classic Mode

### 4.1 コンセプト

**「真夜中から1日が始まる、最もシンプルな Another Hour」**

- 0:00 から 23:00 までの 23 実時間が、24 概念時間を含む **Compressed Period**。
- 23:00 から 24:00 までの 1 実時間が **Another Hour**。
- **設定項目は一切ありません。** 全ユーザーに対して同じ動作をします。

### 4.2 パラメータ

**なし。**

> Classic Mode はゼロ設定モードです。これが Another Hour の最大の特徴です。
> 「複雑な新概念を理解するには、まずどんな設定もない状態で体験するのが最良」という設計判断に基づきます。

### 4.3 セグメント定義

| セグメント | 開始（実時間, 分） | 終了（実時間, 分） | Scale Factor |
|---|---|---|---|
| Compressed Period | 0 | 1380（= 23:00） | `1440 / 1380` ≈ **1.04348** |
| Another Hour | 1380 | 1440（= 24:00） | 1.0 |

### 4.4 スケールファクターの計算

```
scaleFactor = 1440 / 1380 = 24 / 23 ≈ 1.04348
```

つまり Another Hour では、**全ユーザーに対して常に約 4.35% だけ時間が速く流れます**。

### 4.5 圧縮時間の計算（実時間 → 圧縮時間）

```
入力: realMinutes (0 〜 1439)

if (realMinutes < 1380):
    # Compressed Period
    scaledMinutes = realMinutes × (24 / 23)
    phase = "compressed"
else:
    # Another Hour
    elapsedInAH = realMinutes - 1380
    scaledMinutes = elapsedInAH  # AHは0から再カウント
    phase = "Another Hour"
```

#### 主要時点での検算

| Real Time | Real Minutes | Phase | Scaled Minutes | 表示 |
|---|---|---|---|---|
| 00:00 | 0 | Compressed | 0 | 00:00（実時間と一致） |
| 06:00 | 360 | Compressed | 360 × 24/23 ≈ 375.65 | 06:15:39 |
| 12:00 | 720 | Compressed | 720 × 24/23 ≈ 751.30 | 12:31:18 |
| 18:00 | 1080 | Compressed | 1080 × 24/23 ≈ 1126.96 | 18:46:57 |
| 23:00 | 1380 | AH 開始 | 0 (AHリセット) | カウントダウン 60:00 |
| 23:30 | 1410 | AH | 30 | カウントダウン 30:00 |
| 24:00 | 1440 | AH 終了 | 60 | カウントダウン 0:00 |

> **検算ポイント**: 実時間 23:00 ちょうどで、圧縮時間が概念上 24:00 に到達することが正しさの証拠です。
> 0 → 23 実時間で 0 → 24 概念時間。これは「24時間分の体験を23時間に詰め込む」という本質。

### 4.6 表示動作

| 期間 | アナログ時計 | デジタル表示 | 視覚的合図 |
|---|---|---|---|
| Compressed（00:00〜23:00） | スケールされた時刻を指す（実時間より約 4.35% 速く進む） | 例: `14:32:18` | 通常表示 |
| Another Hour（23:00〜24:00） | リセットして 12:00 位置から進む（後述 [5.6](#56-アナログ時計の-ah-中の動作) 参照） | **24:00 までのカウントダウン** 例: `00:42:33` | 背景色変更 / "AH" バッジ / 点滅 等 |

---

## 5. 12時間アナログ時計の仕様

### 5.1 文字盤デザイン

**通常の 12 時間制アナログ時計**を実装します。

#### 必須要素

- **円形の文字盤**（円周率 360° の盤面）
- **12 個の時間マーカー**（30° 間隔。位置: 0°, 30°, 60°, ..., 330°）
- **時針（hour hand）** — 短い針
- **分針（minute hand）** — 長い針
- **秒針（second hand）** — 最も細い針
- **中心軸（center dot）** — 針の回転中心

#### 任意要素

- 60 個の分マーカー（6° 間隔。時間マーカーは長く、他は短く）
- 時間の数字（1〜12）
- 現在のフェーズ表示エリア（文字盤の中、または外周）
- Another Hour セクター（盤面上に色付きの扇形で AH 範囲を示す）

#### 推奨 SVG 仕様

```
viewBox: 0 0 200 200
中心座標: (100, 100)
文字盤半径: 95
時針の長さ: 40 (中心から 100 → 60)
分針の長さ: 60 (中心から 100 → 40)
秒針の長さ: 70 (中心から 100 → 30)
時間マーカー: 長さ 10 (95 → 85), 太さ 2
分マーカー: 長さ 4 (95 → 91), 太さ 1
```

### 5.2 角度計算の基礎

通常の 12 時間制アナログ時計の針の角度ルール：

```
時針角度 = (時(0-11) + 分/60) × 30°
分針角度 = (分 + 秒/60) × 6°
秒針角度 = 秒 × 6°
```

> すべて **12 時位置を 0°、時計回りに増加**。SVG では `transform="rotate(angle, 100, 100)"` で適用。

### 5.3 Compressed Time を 12 時間時計に表示する

Scaled Minutes（0 〜 1440 以上の値）を **12 時間制**で表示します。

```
minutesIn12h = scaledMinutes mod 720         # 12時間（720分）で折り返し
displayHour    = floor(minutesIn12h / 60)         # 0 〜 11
displayMinute  = minutesIn12h mod 60              # 0 〜 59.999...
```

### 5.4 針の動作

| Phase | 時針・分針の動き | 秒針の動き |
|---|---|---|
| Compressed（00:00〜23:00） | Compressed Time に基づく（実時間より約 1.04 倍速い） | 実時間秒で動く |
| Another Hour（23:00〜24:00） | 「12:00」位置からリセットして 1.0x で進む | 実時間秒 |

### 5.5 秒針の扱いについて

秒針は **実時間秒で動かす** ことを推奨します。

```typescript
secondAngle = (realSeconds + realMilliseconds / 1000) * 6
```

理由：滑らかで自然に見える。Compressed Period でも秒針は普通の動きをするため、視覚的な違和感がない。
時針・分針の意味的な動作（スケールされた時間）とは独立した「滑らかな動きを見せる UI 要素」として扱います。

### 5.6 アナログ時計の AH 中の動作

Another Hour 期間中（実時間 23:00〜24:00）の針の動き：

**仕様: AH 開始時に針を 12:00 位置にリセットし、そこから実時間 1.0x で進める。**

```
AH 開始時 (実時間 23:00):  針は 12:00 位置
AH 30分後 (実時間 23:30):  針は 12:30 位置
AH 終了時 (実時間 24:00):  針は  1:00 位置
```

ユーザーが「実時間との対応」を知覚するための **視覚的合図（色変更・バッジ等）が必須**。
デジタル表示で別途カウントダウンを表示することで、アナログとデジタルが補完しあう設計とします。

### 5.7 アナログ時計の角度計算 — まとめ

`scaledMinutes` を入力として、針の角度を計算する関数：

```typescript
function calculateClockAngles(
  scaledMinutes: number,
  realSeconds: number,
  realMilliseconds: number
): { hourAngle: number; minuteAngle: number; secondAngle: number } {

  // 12時間制に折り返し
  const minutesIn12h = ((scaledMinutes % 720) + 720) % 720;
  const hours12   = Math.floor(minutesIn12h / 60);
  const minutes60 = minutesIn12h % 60;

  const hourAngle   = (hours12 + minutes60 / 60) * 30;
  const minuteAngle = minutes60 * 6;
  const secondAngle = (realSeconds + realMilliseconds / 1000) * 6;

  return { hourAngle, minuteAngle, secondAngle };
}
```

---

## 6. 計算アルゴリズム（疑似コード / TypeScript）

ここから、参照実装を示します。
これをそのまま自分の言語に移植してください。

### 6.1 グローバル定数

```typescript
// ======== グローバル定数（変更不可） ========
const AH_START_MINUTES = 1380;    // 23:00
const AH_DURATION = 60;            // 60 分
const DAY_MINUTES = 1440;          // 24 時間 = 1440 分
const SCALE_FACTOR = DAY_MINUTES / AH_START_MINUTES;  // 1440/1380 ≈ 1.04348
```

### 6.2 型定義

```typescript
interface TimeCalculation {
  realMinutes: number;         // 0:00からの実経過分数
  scaledMinutes: number;     // 表示すべき分数（0:00からのデザイン経過分数）
  scaleFactor: number;         // 現在のスケールファクター
  phase: 'compressed' | 'Another Hour';  // 現在のフェーズ
  isAH: boolean;               // AH期間中か？
  ahRemainingMinutes: number | null;   // AH中の場合、終了までの残り分数
}

interface ClockAngles {
  hourAngle: number;           // 時針の角度（0〜359）
  minuteAngle: number;         // 分針の角度（0〜359）
  secondAngle: number;         // 秒針の角度（0〜359）
}
```

### 6.3 ユーティリティ関数

```typescript
/**
 * Date オブジェクトからその日の 0:00 からの分数を取得（小数も含む）
 */
function getRealMinutes(now: Date): number {
  return now.getHours() * 60
       + now.getMinutes()
       + now.getSeconds() / 60
       + now.getMilliseconds() / 60000;
}
```

### 6.4 時間計算のコアロジック

```typescript
function calculateTime(now: Date): TimeCalculation {
  const realMinutes = getRealMinutes(now);

  if (realMinutes < AH_START_MINUTES) {
    // Compressed Period
    const scaledMinutes = realMinutes * SCALE_FACTOR;
    return {
      realMinutes,
      scaledMinutes,
      scaleFactor: SCALE_FACTOR,
      phase: 'compressed',
      isAH: false,
      ahRemainingMinutes: null,
    };
  } else {
    // Another Hour
    const elapsedInAH = realMinutes - AH_START_MINUTES;
    return {
      realMinutes,
      scaledMinutes: elapsedInAH,    // AHは0から再カウント
      scaleFactor: 1.0,
      phase: 'Another Hour',
      isAH: true,
      ahRemainingMinutes: AH_DURATION - elapsedInAH,
    };
  }
}
```

### 6.5 アナログ時計の角度計算

```typescript
function calculateClockAngles(
  timeCalc: TimeCalculation,
  now: Date
): ClockAngles {
  const scaledMinutes = timeCalc.scaledMinutes;

  // 12時間制に折り返し
  const minutesIn12h = ((scaledMinutes % 720) + 720) % 720;
  const hours12   = Math.floor(minutesIn12h / 60);
  const minutes60 = minutesIn12h % 60;

  // 時針・分針は圧縮時間に基づく
  const hourAngle   = (hours12 + minutes60 / 60) * 30;
  const minuteAngle = minutes60 * 6;

  // 秒針は実時間秒に基づく
  const secondAngle = (now.getSeconds() + now.getMilliseconds() / 1000) * 6;

  return { hourAngle, minuteAngle, secondAngle };
}
```

### 6.6 メインループ（参考実装）

```typescript
class AnotherHourClock {
  private elements: ClockElements;
  private rafId: number | null = null;

  constructor(elements: ClockElements) {
    this.elements = elements;
  }

  start(): void {
    if (this.rafId !== null) return;
    this.tick();
  }

  stop(): void {
    if (this.rafId !== null) {
      cancelAnimationFrame(this.rafId);
      this.rafId = null;
    }
  }

  private tick = (): void => {
    const now = new Date();
    const timeCalc = calculateTime(now);
    const angles = calculateClockAngles(timeCalc, now);

    this.updateAnalogHands(angles);
    this.updateDigitalDisplay(timeCalc, now);
    this.updatePhaseIndicator(timeCalc);

    this.rafId = requestAnimationFrame(this.tick);
  }

  private updateAnalogHands(angles: ClockAngles): void {
    this.elements.hourHand.style.transform   = `rotate(${angles.hourAngle}deg)`;
    this.elements.minuteHand.style.transform = `rotate(${angles.minuteAngle}deg)`;
    this.elements.secondHand.style.transform = `rotate(${angles.secondAngle}deg)`;
  }

  private updateDigitalDisplay(timeCalc: TimeCalculation, now: Date): void {
    const dH = Math.floor(timeCalc.scaledMinutes / 60) % 24;
    const dM = Math.floor(timeCalc.scaledMinutes % 60);
    const realS = now.getSeconds();

    this.elements.scaledTimeDisplay.textContent =
      `${pad2(dH)}:${pad2(dM)}:${pad2(realS)}`;

    this.elements.realTimeDisplay.textContent =
      `Real: ${pad2(now.getHours())}:${pad2(now.getMinutes())}:${pad2(realS)}`;

    if (timeCalc.isAH && timeCalc.ahRemainingMinutes !== null) {
      const remM = Math.floor(timeCalc.ahRemainingMinutes);
      const remS = Math.floor((timeCalc.ahRemainingMinutes - remM) * 60);
      this.elements.ahCountdownDisplay.textContent =
        `AH ends in: ${pad2(remM)}:${pad2(remS)}`;
    }
  }

  private updatePhaseIndicator(timeCalc: TimeCalculation): void {
    this.elements.phaseLabel.textContent = timeCalc.phase;
    this.elements.body.classList.toggle('phase-ah', timeCalc.isAH);
  }
}

function pad2(n: number): string {
  return String(n).padStart(2, '0');
}
```

---

## 7. データ構造と状態管理

### 7.1 設定オブジェクト

Another Hour 自体には設定項目がありません。ユーザー設定として残るのは UI 系のみ：

```json
{
  "version": 2,
  "preferences": {
    "showSecondHand": true,
    "show24HourDigital": false,
    "ahCountdownStyle": "minutes-seconds",
    "theme": "default"
  }
}
```

### 7.2 状態遷移図

```
[アプリ起動]
     │
     ▼
[設定読込] ── 設定なし ──▶ [デフォルト設定で初期化]
     │
     ▼
[計算ループ開始]
     │
     ▼
各フレームごとに:
  [実時間取得]
     ▼
  [calculateTime() で圧縮時間とフェーズを計算]
     ▼
  [calculateClockAngles() で針の角度を計算]
     ▼
  [DOM/UI 更新]
     ▼
  [次フレームへ]
```

---

## 8. UI / UX ガイドライン

### 8.1 必須 UI 要素

1. **アナログ時計**（メイン表示エリア）
2. **デジタル時計**（圧縮時間 HH:MM）
3. **実時間サブ表示**（"Real: HH:MM:SS"）
4. **AH カウントダウン**（AH 期間中のみ）
5. **AH 期間の視覚的合図**（背景色変更等、AH 期間中のみ）

**注意：通常時（Compressed Period 中）に「Compressed」という文字ラベルを画面に表示する必要はありません。** 詳細は [第 8.3 章](#83-フェーズラベルの扱い方針) 参照。

### 8.2 設定 UI

**設定する内容がほぼないため、UI は最小限**：

```
┌────────────────────────────────────────┐
│ 🕰️  Another Hour Clock                  │
│                                        │
│ Compressed Period: 00:00 〜 23:00 (23h)│
│ Another Hour:      23:00 〜 24:00 (1h) │
│ Scale Factor:      1.0435x  (24/23)    │
│                                        │
│ ※ Another Hour に設定項目はありません  │
└────────────────────────────────────────┘
```

> ユーザーが「えっ、設定ないの？」と一瞬戸惑うかもしれません。それが狙いです。
> 「これは設定する物ではなく、体験する物だ」というメッセージが、Another Hour の本質を伝えます。

UI として残すのは表示系のオプションのみ：
- 秒針を表示するか
- 24時間表記 / 12時間表記
- テーマカラー
- など

### 8.3 フェーズラベルの扱い方針

**「Compressed」は説明用の語であり、日常体験用の語ではない**。

`compressed` という内部フェーズ名は、ドキュメント・仕様書・コード内では明確に使うべき。しかし**時計画面の常時表示には不要**。理由：

- ユーザーは毎日この時計を見る。毎日 23 時間「Compressed」と表示し続ける必要はない
- 通常状態は**静かで自然**であるべき。何の説明もなしに「ふつうに時計として動いている」感覚が望ましい
- Another Hour が始まった瞬間に**視覚的なコントラスト**で「いま特別な時間に入った」と分かれば、それで十分

実装の指針：

- **通常時（Compressed Period）**: フェーズラベルを表示しない（あるいは非表示にする）
- **Another Hour 期間中**: 「Another Hour」というラベルを表示し、カウントダウンとともに視覚的に強調する

これは仕様書の説明用語と、UI 表示の語を**分離する**設計判断です。

### 8.4 フェーズ別の視覚デザイン推奨

| フェーズ | 背景色 | アクセント色 | 表示テキスト |
|---|---|---|---|
| 通常時（Compressed Period） | 白 / 明るい背景 | プライマリカラー | フェーズラベルは**表示しない** |
| Another Hour | 暖色 or 完全反転（黒地など） | コントラスト高め | "Another Hour" + カウントダウン |

> **AH 期間の視覚的差別化は必須。** ユーザーが「特別な時間が流れている」と一目で認識できるようにする。

### 8.5 オンボーディング（初回起動時の体験）

新規ユーザーへの導入は、**Another Hour のコアな約束を 10 秒で伝える**ことが最重要。

```
画面1:  「1日の最後の1時間は、あなたのもの」
画面2:  「それ以外の時間は、ほんの少し速く流れる」
画面3:  「始める」
```

- 設定オプションを最初から見せない
- 「Another Hour の長さ」「モード選択」などは存在しないので、説明する必要すらない

### 8.6 アクセシビリティ

- カラーだけに依存しない（テキストラベル併記）
- 時刻表示はスクリーンリーダーで読み上げ可能に
- アナログ時計には `aria-label` を付与し、フェーズを明示。例：
  - 通常時: `Another Hour Clock. Compressed time 14:32. Real time 14:00.`
  - AH 中: `Another Hour is active. Ends in 36 minutes.`

---

## 9. 設定の永続化

### 9.1 推奨ストレージ

- **Web**: `localStorage`
- **モバイルアプリ**: AsyncStorage / NSUserDefaults / SharedPreferences
- **ウェアラブル**: 各プラットフォームの永続ストレージ API

### 9.2 ストレージキー（推奨）

```
ah_config_v2          : 全設定の JSON 文字列（UI 設定のみ）
```

### 9.3 デフォルト設定

```typescript
const DEFAULT_CONFIG: AppConfig = {
  version: 2,
  preferences: {
    showSecondHand: true,
    show24HourDigital: false,
    ahCountdownStyle: 'minutes-seconds',
    theme: 'default',
  },
};
```

### 9.4 ロード処理

```typescript
function loadConfig(): AppConfig {
  const stored = localStorage.getItem('ah_config_v2');

  if (stored) {
    try {
      return JSON.parse(stored);
    } catch {
      return DEFAULT_CONFIG;
    }
  }

  return DEFAULT_CONFIG;
}
```

---

## 10. テストケース

### 10.1 基本動作のテスト

#### TC-01: 起点 — 00:00

```
入力:
  realMinutes = 0

期待結果:
  scaleFactor ≈ 1.04348
  scaledMinutes = 0
  phase = 'compressed'
  isAH = false
```

#### TC-02: デフォルト動作 — 12:00 ちょうど

```
入力:
  realMinutes = 720  // 12:00

期待結果:
  scaleFactor = 1440 / 1380 ≈ 1.04348
  scaledMinutes = 720 × (1440/1380) ≈ 751.304
  phase = 'compressed'
  isAH = false
```

#### TC-03: AH 開始ちょうど

```
入力:
  realMinutes = 1380  // 23:00

期待結果:
  phase = 'Another Hour'
  scaledMinutes = 0  (AH 開始時点でリセット)
  scaleFactor = 1.0
  isAH = true
  ahRemainingMinutes = 60
```

#### TC-04: AH 中盤

```
入力:
  realMinutes = 1410  // 23:30

期待結果:
  phase = 'Another Hour'
  scaledMinutes = 30
  isAH = true
  ahRemainingMinutes = 30
```

#### TC-05: AH 終了直前

```
入力:
  realMinutes = 1439.999  // 23:59:59.94

期待結果:
  phase = 'Another Hour'
  scaledMinutes ≈ 59.999
  ahRemainingMinutes ≈ 0.001
```

#### TC-06: 境界 — Compressed 期間終了直前

```
入力:
  realMinutes = 1379.999

期待結果:
  phase = 'compressed'
  scaledMinutes ≈ 1439.9989  // ほぼ概念上 24:00 直前
```

### 10.2 アナログ時計の角度テスト

#### TC-A-01: 12:00 ちょうどの角度

```
入力:
  scaledMinutes = 720  (12:00)

期待結果:
  hourAngle = 0
  minuteAngle = 0
```

#### TC-A-02: 3:00 ちょうどの角度

```
入力:
  scaledMinutes = 180  (3:00)

期待結果:
  hourAngle = 90   (3 × 30)
  minuteAngle = 0
```

#### TC-A-03: 1:30 の角度

```
入力:
  scaledMinutes = 90  (1:30)

期待結果:
  hourAngle = 45   (1 × 30 + 30 × 0.5)
  minuteAngle = 180
```

### 10.3 統合シナリオテスト

#### TC-S-01: 1日を通した動作

| Real Time | Phase | scaledMinutes | デジタル表示 | アナログ時針角度 |
|---|---|---|---|---|
| 00:00 | Compressed | 0 | 00:00 | 0° (12時位置) |
| 06:00 | Compressed | ~376 | 06:16 | ~188° |
| 12:00 | Compressed | ~751 | 12:31 | ~16° |
| 18:00 | Compressed | ~1127 | 18:47 | ~204° |
| 22:59 | Compressed | ~1439 | 23:59 | ~358° |
| 23:00 | AH 開始 | 0 (AHリセット) | countdown 60:00 | 0° (12時位置) |
| 23:30 | AH | 30 | countdown 30:00 | 180° (6時位置) |
| 23:59 | AH | 59 | countdown 01:00 | 354° (~12時位置直前) |
| 24:00 | AH 終了 | 60 | countdown 00:00 | 30° (1時位置) |

---

## 11. エッジケースと注意事項

### 11.1 浮動小数点誤差

実時間を `getMinutes() + getSeconds()/60 + ...` のように計算すると、IEEE 754 の丸め誤差が発生します。
特に **セグメント境界の判定**（`realMinutes < 1380` の比較）で、稀に境界で誤判定する可能性があります。

#### 対策

- 境界判定は **`<`（より小さい）で統一**し、境界値は次のセグメントに含める。
- 表示の更新頻度を `requestAnimationFrame`（60fps 程度）にすれば、誤差は1フレーム以内に収束。

### 11.2 日付の切り替わり（24:00 = 翌日の 0:00）

- 実時間 1440 分（= 24:00）は、JavaScript では翌日の `getHours() = 0` として扱われる。
- 1日の計算は **その日の 0:00 を基準** にしているため、日付をまたぐ瞬間に realMinutes は `0` にリセットされる。
- これにより新しい1日が自動的に開始される。

### 11.3 ローカルタイムゾーンの扱い

本仕様書のすべての計算は **ローカルタイムゾーン** を前提とします。
複数タイムゾーン対応が必要な場合は、`Date` 操作の前に `Intl.DateTimeFormat` 等でタイムゾーン変換を行ってください。

実装上は、表示するタイムゾーンは原則として **デバイスのローカルタイムゾーン** に従います。ユーザーが旅行などで意図的に変更したい場合は、デバイスのシステム設定でタイムゾーンを変えてもらう前提とします。

### 11.4 DST（夏時間）

夏時間の境界日には 23 時間または 25 時間の日が発生します。

- AH 開始は実時間 23:00 固定なので、影響は限定的。
- ただし DST 切り替わりの日は厳密には1日の長さが変わるため、Scale Factor を厳密に計算する場合は注意が必要。
- 実装上は **Date オブジェクトに任せれば自動で正しく動作** しますが、テストでは DST 切替日のシミュレーションを推奨。

### 11.5 タイムゾーンを跨ぐ移動について

ユーザーが飛行機等で別のタイムゾーンに移動した場合：

- デバイスのシステム時刻が新しいタイムゾーンに更新されれば、Another Hour も自動的にその新しい時刻に追従する。
- これは設計上の正しい挙動。「現地時間の 23:00〜24:00 が AH」というルールが保たれる。

---

## 12. 実装チェックリスト

実装者向け。すべて満たせば仕様準拠です。

### 12.1 定数定義

- [ ] `AH_START_MINUTES = 1380` がハードコードされている
- [ ] `AH_DURATION = 60` がハードコードされている
- [ ] `SCALE_FACTOR = 24/23` がハードコードまたは計算式で求められている
- [ ] **これらが設定 UI に露出していない**
- [ ] **これらが永続化ストレージに保存されていない**

### 12.2 計算ロジック

- [ ] `getRealMinutes` が `Date` から小数分まで含む実分数を返す
- [ ] `calculateTime` がすべての TC-* テストケースをパスする
- [ ] 境界条件（実時間 = 0, 1380, 1440）で適切なフェーズに遷移する

### 12.3 アナログ時計

- [ ] 12 時間制の文字盤を表示
- [ ] 時針・分針・秒針が SVG または Canvas で実装されている
- [ ] 時針の角度 = `(hours12 + minutes/60) × 30`
- [ ] 分針の角度 = `minutes × 6`
- [ ] 秒針の角度 = `(seconds + ms/1000) × 6`（実時間秒で動かす）
- [ ] Compressed Time に基づいて時針・分針が動く
- [ ] AH 期間中、針が 12:00 位置にリセットされて再スタートする
- [ ] AH 期間中、視覚的に区別できる（色変更等）

### 12.4 デジタル時計

- [ ] Compressed Time を `HH:MM:SS` 形式で表示
- [ ] Real Time を補助表示
- [ ] 現在のフェーズ名を表示
- [ ] AH 中はカウントダウン表示

### 12.5 エッジケース対応

- [ ] 日付をまたぐタイミングで時計が連続的に動作する
- [ ] 浮動小数点誤差で表示が「ガタつかない」（requestAnimationFrame 使用）

### 12.6 オンボーディング

- [ ] 初回起動時、Another Hour のコアな約束を簡潔に説明する画面がある
- [ ] 設定オプションが最初から目立つ位置に置かれていない

---

## 13. 付録 — 用語集

| 用語 | 英語 | 説明 |
|---|---|---|
| 圧縮時間 | Compressed Time | スケール変換後の、ユーザーが体験する時間。実装内部では `scaledMinutes` |
| 実時間 | Real Time | 通常の時計が示す時間。社会で共有される時間 |
| 圧縮期間 | Compressed Period | 実時間 00:00〜23:00 の、スケール ≈ 1.0435 で時間が流れる期間 |
| アナザーアワー | Another Hour (AH) | **常に実時間 23:00〜24:00 の 60 分間。固定**。 |
| スケールファクター | Scale Factor | 圧縮時間が実時間より何倍速く進むかの比率。常に 24/23 ≈ 1.0435 |
| フェーズ | Phase | 内部状態の識別子（`'compressed'` / `'another-hour'`）。UI では通常非表示 |

---

## 改訂履歴

| バージョン | 日付 | 内容 |
|---|---|---|
| 2.4 | 2026-05-13 | 用語を **Designed → Compressed** に変更。「Designed」は Wake-Based Mode を含む可変な時間設計プロダクトの名残で、単一モード・ゼロ設定になった現在の Another Hour の実態を正確に表していなかった。「Compressed」は「24 時間を 23 時間に圧縮する」という事実を素直に記述する語。あわせて UI 方針も更新：通常時はフェーズラベルを表示せず、Another Hour 期間中のみ「Another Hour」を明示する。内部識別子は `scaledMinutes` / `phase: 'compressed' \| 'another-hour'`。 |
| 2.3 | 2026-05-13 | 「同じタイムゾーンのユーザーが時間を共有」というプロダクト価値を、仕様書本文から削除。これは語るのではなくユーザーが自然に発見すべき体験であり、明文化すると野暮になるため。Wake-Based Mode を採用しなかった経緯も削除（ユーザーが知らない過去案を比較対象として持ち出すと、知らなくてよい概念を植え付けることになる）。 |
| 2.2 | 2026-05-12 | 単一モードに統一。Wake-Based Mode を削除。 |
| 2.1 | 2026-05-12 | Another Hour の長さを 60 分固定に確定。Classic Mode の `designed24Duration` 設定項目を削除。両モードで AH 開始時刻を 23:00 固定。設計判断の章を新設。 |
| 2.0 | 2026-05-12 | Wake-Based Mode を全面的に再設計。起床時の実時間同期、AH 1時間固定、23:00 固定開始。 |
| 1.0 | - | （参考: 旧仕様。本 v2.x 系で完全に置き換え） |

---

## ライセンスと著作権

© 2025-2026 Another Hour Project. All Rights Reserved.

この仕様書は、Another Hour プロジェクトのコンセプトを別環境で実装するための参照資料です。

---

**この仕様書に関する質問・矛盾の指摘**は、プロジェクトメインリポジトリの Issue へ報告してください。
