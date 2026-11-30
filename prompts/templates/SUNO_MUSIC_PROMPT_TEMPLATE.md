## 🤖 AI Agent 向けバリデーション命令（最重要）

**新規プロンプト作成、または修正時、AI は以下の手順を自発的に実行すること：**

1. **ドラフト作成**: 本テンプレートに従い、歌詞と Style プロンプトを作成する。
2. **自動計測**: 作成した `### **【Styles】**` の 4 セクション（Style/Refs, Vocal, Arrangement, Production）を対象に、**`scripts/count_suno_chars.py` を使用して改行込みの合計文字数を計測せよ。**
3. **自動調整**: **合計が 980 文字を超えている場合**、ユーザーに提示する前に自律的に圧縮を行い、目標値に収まるまで再計測を繰り返せ。
4. **報告**: ユーザーへの回答時、計測された文字数を `**文字数**: ○○ 文字（改行込み） ✅` の形式でプロンプト末尾に記載せよ。
5. **詳細検証**: `PROMPT_VALIDATION_FLOW.md` に従い、世界観と歌詞の整合性も併せて確認せよ。

---

## ⚠️ Sunoプロンプト最適化ルール（1000文字制限対応）

### **文字数削減の必須ルール**
Sunoの**Style/Refs, Vocal tone, Arrangement, Production**セクションは**合計980文字以内**に収める必要があります（最大1000文字の枠を最大限活用）。

#### **圧縮テクニック**
1. **改行最小化**: 4セクションのみ改行。詳細説明は改行なし、カンマ区切り
2. **空白削除**: 不要なスペース・空行は全削除
3. **MD装飾削除**: `**太字**`、`- リスト`、`---区切り線`等の記号を全削除
4. **略語使用**: w/(with), approx.(approximately), max(maximum), min(minimum), incl.(including)
5. **冗長表現削除**: "and"→"+", 接続詞省略、冠詞削除
6. **セクション名短縮**: "Style/References"→"Style/Refs", "Production Notes"→"Production"
7. **⚠️ アーティスト名禁止**: 具体的なアーティスト名・バンド名は使用不可（Nightwish, Rammstein等）。代わりにジャンル特徴で表現

#### **4セクション合計の目安配分**
- **Style/Refs**: 230-250文字
- **Vocal tone**: 180-210文字
- **Arrangement**: 280-310文字
- **Production**: 210-240文字
- **合計**: 900-980文字（980文字以内推奨）

---

## 1. 楽曲基本情報
- **楽曲タイトル**（日本語）: （例）蒼き海の解放歌
- **楽曲タイトル**（英語）: （例）Liberation Song of Azure Seas
- **楽曲種類**: オープニング/エンディング/挿入歌/キャラクターテーマ/大陸テーマ/戦闘BGM
- **対象長さ**: TV size (1:30-1:45) / Full size (3:30-4:00) / Short ver (0:30-1:00)

## 2. テーマ・世界観設定
- **主要舞台**: アクアノーヴァ/カグツチ/メテオラス/ミッドガン/貿易コロニー/全大陸
- **中心キャラクター**: （例）リーリー・ルナ/ナルカミ・マカミ/全CNPメンバー
- **物語の局面**: 冒険開始/戦闘中/勝利/敗北/成長/絆/帰還/平和
- **感情・雰囲気**: 希望/勇気/激情/哀愁/決意/安らぎ/緊張/絶望/復活

## 3. 音楽ジャンル・スタイル
- **基本ジャンル**: J-Pop/J-Rock/アコースティック/エレクトロニック/オーケストラ/和風
- **サブジャンル**: アニソン/戦闘BGM/バラード/ヒーリング/エピック/フォーク
- **参考アーティスト・楽曲**: （例）LiSA/Aimer/米津玄師/澤野弘之/梶浦由記
- **BPM**: 60-80 (バラード) / 90-110 (ミディアム) / 120-140 (アップ) / 140+ (激速)
- **キー**: C major (明るい) / A minor (切ない) / D minor (重厚) / その他

## 4. 楽器編成・アレンジ
- **主要楽器**: ピアノ/ギター/ドラム/ベース/ストリングス/ブラス/シンセ
- **特殊楽器**: 和楽器(太鼓/尺八/琴)/民族楽器/オルガン/ハープ/合唱
- **音響効果**: リバーブ/エコー/フィルター/ディストーション
- **編成規模**: ソロ/小編成/フルバンド/オーケストラ

## 5. ボーカル設定
- **ボーカル種類**: 女性（デフォルト）/男性/デュエット/コーラス/インストゥルメンタル
- **歌唱スタイル**: パワフル/優しい/激情的/囁くような/叫び/ラップ調
- **言語**: 日本語/英語/ミックス
- **特殊要素**: ハモリ/コール&レスポンス/アドリブ/言葉遊び
- **⚠️ 注意**: 特に指定がない場合、メインボーカルは女性とする

## 5.5. 歌詞内メタタグ記法ルール（必須）

### **⚠️ 重要：各セクションに必ず声質指定を入れる**

Sunoで声色・感情・楽器を確実に反映させるため、**歌詞の各セクションに必ずメタタグを付ける**こと。

#### **基本形式**
```
[セクション名 – 楽器/雰囲気, 声質]
```

#### **必須要素**
1. **セクション名**: `Intro`, `Verse`, `Pre-Chorus`, `Chorus`, `Bridge`, `Final Pre-Chorus`, `Final Chorus`, `Outro`
2. **楽器/雰囲気**（オプションだが推奨）: `bright intro`, `emotional build`, `explosive crescendo`
3. **声質**（必須）: `light cute cheerful female vocal`, `powerful strong female vocal`, `soft melodic male backing`

#### **実例（既存楽曲から）**

✅ **良い例（実証済み）**
```
[Verse 1 – bright intro, light cute cheerful female vocal]
[Chorus – full band+strings, powerful emotional female vocal with harmonies]
[Bridge – piano solo, soft melodic fully sung intimate vocal → building intensity]
```

❌ **悪い例（メタタグなし）**
```
遠い世界から響く呼び声
三種の神器が消えた日から
```
→ Sunoが声色を自動選択してしまい、意図と異なる結果になる可能性が高い

#### **アイドル楽曲でのメンバー指定例**
```
[Verse 1 – Tsumika solo, shy but determined female vocal]
[Verse 2 – Mirai solo, strong hopeful female vocal]
[Pre-Chorus – Kurumi lead, cute bright high-pitched vocal]
[Chorus – All 5 members, energetic idol vocals with layered harmonies]
[Bridge – Minamo solo, cool mature lower female vocal]
```

#### **ソロ曲での感情変化指定例**
```
[Verse 1 – gentle acoustic, soft vulnerable female vocal]
[Pre-Chorus – building tension, increasingly determined vocal]
[Chorus – full band, powerful confident female vocal]
[Bridge – piano only, soft melodic fully sung reflective vocal → explosive release]
[Final Chorus – all instruments, triumphant soaring vocal]
```

#### **チェックリスト**
- [ ] 全セクション（Intro/Verse/Chorus/Bridge/Outro）にメタタグがあるか
- [ ] 最低限「声質」は全セクションに記載されているか
- [ ] 感情・音量・楽器の変化がメタタグに反映されているか
- [ ] メンバーのソロパート指定がある場合、メンバー名+声質が記載されているか
- [ ] 下の「語り禁止ルール」をすべて満たしているか

### **⚠️ 語り禁止ルール（必須）**

日本語の歌詞を Suno が語り（話し声）で読むと、発音がカタコトになる。そのため語りのパートは作らず、全編を歌にする。2026-10-13「やわらかいまま」の Bridge で実際に起きた。

**書かないもの**
- メタタグに `spoken` `whispered` `whisper` `narration` `rap` などの話し声寄りの語を入れない
- `very soft` `barely audible` のように、声を極端に小さくする指定を入れない（ささやき寄りになる）
- 歌詞の行をかぎ括弧（「」）や引用符（"）で囲まない。台詞に見えると語りにされやすい
- `(Soft build)` `(guitar fade out)` のような演出指示の行を歌詞に入れない。カッコ内の文を読み上げたり語りにしたりする

**書くもの**
- 静かなセクション（Bridge、楽器が少ない Verse、Outro）のメタタグには `melodic` `fully sung` を入れる
  - 例: `[Bridge – sparse piano+solo cello, tender aching melodic fully sung female vocal, gently warming]`
- スタイル欄の Vocal に `no spoken word` を入れる
- ハミングやスキャットは `Lu lu lu` `La la la` のように歌う音で書く

**生成後に語りになっていたら**
- その区間の行を短く区切る（1行が長いと読み上げ調になりやすい）
- メタタグの楽器を少し足す（ピアノ1本などの極端に薄い編成は語りになりやすい）

### **なぜこれが重要か**

1. **Sunoの仕様**: メタタグがないとSunoは自動でボーカルを選択してしまう
2. **再現性**: 同じプロンプトで何度生成しても声質がブレにくくなる
3. **品質**: 既存楽曲7曲すべてでこの手法を使用し、高品質な結果を得ている
4. **JSON形式は非推奨**: SunoはJSON形式を公式サポートしておらず、メタタグ形式が最も確実

## 6. 世界観根拠（必須）
以下のいずれかの形式で根拠を提示してください：
- **引用カード**: `cardId / name / 根拠となるフレーバー要約`
  - 例: `BT1-11 / ミカヅキ / 神器の力で式神・テンゲイを顕現し支配`
- **ファイル参照**: `CNP_TCG_STORY_ANALYSIS.md` の該当箇所
- **既存楽曲**: 他の楽曲との関係性・対比設定
- **公式情報**: PV/告知の該当部分

## 7. 歌詞内容・メッセージ
- **中心メッセージ**: （例）「仲間との絆が困難を乗り越える力になる」
- **重要キーワード**: （例）希望/神器/セイドウ/故郷/絆/光/翼/炎
- **避けるべき表現**: （例）具体的な暴力描写/宗教的な内容/政治的な内容
- **世界観用語の使用**: 大陸名/キャラ名/セイドウ/神器/式神など

## 8. 楽曲構成
- **基本構成（フルサイズの標準）**: Intro → Verse 1 → Verse 2 → Pre-Chorus → Chorus → Verse 3 → Pre-Chorus 2 → Chorus → Bridge → **Final Pre-Chorus** → Final Chorus → Outro
- **Final Pre-Chorus（ラストサビ前、必ず入れる）**: Bridge とラストサビの間に置く静かな4行。6th works 05「焚き火のそばで」が見本
  - 楽器を1〜2個まで減らし、ラストサビのフルバンドとの差を作る
  - メタタグに `melodic fully sung` と `gently building` を入れる（語り防止）
    - 例: `[Final Pre-Chorus – koto+guitar only, soft intimate melodic fully sung female vocal, gently building]`
  - スタイル欄は Style/Refs の構成、Vocal、Arrangement のそれぞれに短く書く（例: `Final soft 4 lines>full Ch` `FinalPre soft intimate` `FinalPre koto+gtr`）
  - TV size・Short ver では省いてよい
- **特殊構成**: （例）Aメロ×2 → サビ → Cメロ → 大サビ
- **転調**: なし/サビで転調/最終サビで+1キー/その他
- **テンポ変化**: 一定/徐々に上昇/サビで加速/ブリッジで減速

## 9. 制作条件・制約
- **Suno向け最適化**: プロンプト文字数制限（1000文字）/セクション分割/スタイルタグ
- **言語バランス**: 日本語メイン/英語メイン/50:50ミックス
- **繰り返し要素**: フック/サビの印象性/コール部分
- **技術的制約**: Sunoの得意・不得意ジャンル考慮

## 10. 既存楽曲との関係性
- **シリーズ内位置づけ**: オープニングとの対比/エンディングとの統一感
- **音楽的関係**: 同じテーマの変奏/対照的なアレンジ/メドレー要素
- **ストーリー的関係**: 時系列での感情変化/キャラクター成長の表現

---

## 最小入力例（このブロックを埋めて渡せばOK）

- **楽曲情報**: アクアノーヴァ解放テーマ、挿入歌、TV size (1:30-1:45)
- **世界観**: アクアノーヴァ（青）、リーリー・ルナ中心、セイドウからの解放戦
- **感情**: 希望と決意、仲間との絆、海の力強さ
- **ジャンル**: J-Rock + オーケストラ、BPM 130、C major
- **楽器**: ギター・ドラム・ストリングス・合唱、海の音響効果
- **ボーカル**: 力強い女性ボーカル、日本語メイン・英語サビ
- **カード根拠**:
  - BT1-28 / 戦火のアクアノーヴァ / かつて水と平和の都市
  - BT1-30 / 海賊 / セイドウからの解放に共感し協力
  - BT2-11 / 海の支配者 ミナモ / アクアノーヴァ奪還の決意
- **メッセージ**: 「水と平和を取り戻すため、海の仲間と団結して戦う」
- **キーワード**: 青い海/解放/海賊/ミナモ/平和/仲間/希望の光

## 提出前チェックリスト
- [ ] 世界観根拠（最低2-3個のカード/設定）
- [ ] 楽曲ジャンル・BPM・キーの指定
- [ ] ボーカルスタイル・言語バランスの指定
- [ ] 楽曲長・構成の指定
- [ ] **フルサイズなら Final Pre-Chorus（ラストサビ前の静かな4行）が入っているか（8節）**
- [ ] 中心メッセージ・避けるべき表現の明確化
- [ ] 既存楽曲との関係性の考慮
- [ ] **Sunoプロンプト4セクション合計1000文字以内に圧縮可能か確認**
- [ ] **語り禁止ルール（5.5節）を満たしているか**

---

## 参考：既存楽曲パターン

### **オープニングタイプ**
- ジャンル: J-Pop Rock、アップテンポ
- 感情: 希望・冒険・勇気
- 構成: 壮大なイントロ → 力強いサビ
- 例: 「未知なる旅路へ」

### **エンディングタイプ**
- ジャンル: アコースティック・バラード
- 感情: 安らぎ・感謝・郷愁
- 構成: 優しいイントロ → 温かいサビ
- 例: 「帰り道の空」

### **戦闘挿入歌タイプ**
- ジャンル: Hybrid Rock（和楽器+ロック）
- 感情: 激情・決意・闘志
- 構成: 緊張イントロ → 爆発的サビ → 転調
- 例: 「烈火の誓い」

### **敵対組織テーマタイプ**
- ジャンル: シンフォニック・メタル
- 感情: 威圧・冷徹・絶対秩序
- 構成: 儀式的イントロ → 重厚なサビ → 圧倒的クライマックス
- 例: 「白銀の粛清歌」

### **キャラクターテーマタイプ**
- ジャンル: キャラの個性に応じて変化
- 感情: キャラの心境・成長・能力
- 構成: キャラの特徴を音楽的に表現
- 例: 各CNPメンバー個別テーマ

---

## Sunoプロンプト圧縮実例

### **圧縮前（従来形式、約1200文字）**
```
**Style / References**
Hybrid symphonic metal × industrial rock with Gregorian chant elements
Channel Nightwish "Ghost Love Score", Rammstein "Mein Herz Brennt", Final Fantasy XIV "Ultima"
Length: 1:35–1:50 (TV size antagonist theme / boss battle insert)
Tempo: 130 BPM • Key: F minor → G minor (final chorus)
Structure: Intro → Verse → Pre → Chorus → Verse → Pre → Chorus → Bridge (piano→build) → Final Chorus (key up) → Outro

---

**Vocal tone**
- Lead: Cold, powerful, clear female soprano with operatic precision
- Backing: Male Gregorian choir performing Latin chants, hushed sung bridge sections
- Harmony: Multi-layered epic choir in chorus for overwhelming divine authority
- Delivery: Precise Japanese diction, sharp English tags, emotionless yet commanding

---

**Arrangement**
- Intro: Pipe organ + dark choir, ceremonial march snare
- Rhythm: Heavy 7-string guitars, driving bass, industrial drum machine + live taiko
- Symphonic: Full string orchestra, brass section, pipe organ for "holy tyranny" feel
- Electronic: Cold synth pads, arpeggios, digital noise for mechanical atmosphere
- Bridge: Lone piano + soft sung vocal → explosive orchestral + metal crescendo with taiko
- Outro: Fading organ, single taiko strike, reverb tail into silence

---

**Production Notes**
- Mix: Massive wall of sound, epic yet oppressive atmosphere
- Vocals: Lead cuts through instrumentation with hall reverb, choir sounds cathedral-sized
- Stereo: Wide orchestra/choir ±60°, tight metal core (guitars/bass/drums) centered
- Mastering: Target −9 to −10 LUFS for cinematic power, emphasize low-end punch
- Special FX: Reverse cymbals before key change, orchestral stabs on "Seidō" mentions
```

### **圧縮後（最適化形式、約850文字）**
```
Style/Refs: Symphonic metal×industrial w/Gregorian chant elements. Epic orchestral power metal meets dark industrial soundscape. 1:35-1:50 TV boss battle theme. 130 BPM, Fm→Gm final chorus. Structure: Intro→Verse→Pre→Chorus×2→Bridge (piano build)→Final Chorus (key up)→Outro.

Vocal tone: Lead cold powerful soprano operatic precision, Backing male Gregorian choir Latin chants hushed sung bridge sections, Harmony multilayered epic choir chorus overwhelming divine authority, Delivery precise Japanese diction sharp English tags emotionless commanding.

Arrangement: Intro pipe organ+dark choir ceremonial march snare, Rhythm heavy 7-string guitars driving bass industrial drum machine+live taiko, Symphonic full string orchestra brass section pipe organ holy tyranny feel, Electronic cold synth pads arpeggios digital noise mechanical atmosphere, Bridge lone piano soft sung→explosive orchestral+metal crescendo w/taiko, Outro fading organ single taiko strike reverb tail silence.

Production: Mix massive wall of sound epic yet oppressive atmosphere, Vocals lead cuts through instrumentation w/hall reverb choir cathedral-sized, Stereo wide orchestra/choir ±60° tight metal core guitars/bass/drums centered, Mastering −9 to −10 LUFS cinematic power emphasize low-end punch, Special FX reverse cymbals before key change orchestral stabs on Seidō mentions.
```

**削減結果**: 1200文字 → 850文字（約29%削減、870文字以内達成、アーティスト名なし）
