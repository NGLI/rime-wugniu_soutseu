# 蘇州吳語拼音輸入方案

配方：℞ **NGLI/rime-wugniu_soutseu**

基於 [Rime](https://rime.im/) 的蘇州吳語拼音輸入方案。

拼音方案爲 [吳語學堂式拼音](https://github.com/NGLI/rime-wugniu_soutseu#音系及拼音方案)，同時兼容 [吳語協會式拼音](http://wu-chinese.com/romanization/)。

## 詞彙表（可選）

原方案預設只載入單字表。兩份詞彙表均採用繁體詞形，依《蘇州方言詞典》的國際音標（IPA）轉寫爲本方案的吳語學堂式拼音，省略聲調。比對單字表時也忽略聲調。

| 詞彙表 | 編碼數 | 收錄範圍 |
| --- | ---: | --- |
| [主詞彙表](wugniu_soutseu.zytie.dict.yaml) | 6,756 | 每個字的聲韻組合都見於單字表 |
| [異讀詞彙表](wugniu_soutseu.zytie.extra.dict.yaml) | 476 | 至少有一個字或讀音未見於單字表 |

同一詞形有多種拼音時分別計數。兩表合計 7,232 組編碼，共 7,188 個不同詞形。異讀的分類僅反映詞典與單字表的差異，不判定讀音正誤，也不改動原有單字及讀音。

### 安裝蘇州方案及《蘇州方言詞典》詞彙表

#### 複製檔案

將所需檔案放在同一個 Rime 用戶目錄中。反查功能需要朙月拼音（`luna_pinyin`）和五筆畫（`stroke`）。

- **首次安裝**時，使用主詞彙表請複製前三個檔案。若要同時使用異讀詞彙表，請複製全部四個檔案。
- **已安裝「吳語（蘇州）」**時，保留原方案和單字表，只需複製所選的詞彙表。請先備份自行修改的單字表，再按下文設定載入清單。

| 檔案 | 用途 |
| --- | --- |
| [wugniu_soutseu.schema.yaml](wugniu_soutseu.schema.yaml) | 「吳語（蘇州）」輸入方案 |
| [wugniu_soutseu.dict.yaml](wugniu_soutseu.dict.yaml) | 單字表，在此設定要載入的詞彙表 |
| [wugniu_soutseu.zytie.dict.yaml](wugniu_soutseu.zytie.dict.yaml) | 主詞彙表 |
| [wugniu_soutseu.zytie.extra.dict.yaml](wugniu_soutseu.zytie.extra.dict.yaml) | 異讀詞彙表（可選） |

#### 啓用蘇州方案

已能選用「吳語（蘇州）」的用戶可跳過此步。首次安裝時，在用戶目錄的 `default.custom.yaml` 中加入以下設定。若已有 `patch`，請合併到原節點。若已有方案清單，僅在清單末尾追加 `- schema: wugniu_soutseu`。

```yaml
patch:
  "schema_list/+":
    - schema: wugniu_soutseu
```

#### 選用詞彙表

複製詞彙表後，打開 `wugniu_soutseu.dict.yaml`，在檔頭找到以下三行。

```yaml
#import_tables:
#  - wugniu_soutseu.zytie
#  - wugniu_soutseu.zytie.extra
```

- **只用主詞彙表**時，去掉前兩行開頭的 `#`，保留第三行的 `#`。
- **同時使用兩表**時，去掉三行開頭的 `#`。

請保留 `#` 後的空格。若沿用舊版單字表，請先將這三行複製到 `use_preset_vocabulary: true` 與 `...` 之間。若已有 `import_tables`，只需將所選的列表項去掉 `#` 後加入原有清單。

重新部署 Rime，選擇「吳語（蘇州）」。啓用主詞彙表後，可輸入 `uante` 試打「橫單」（簡體顯示爲「横单」）。

### 資料來源及校對

- 李榮主編，葉祥苓編纂：《蘇州方言詞典》（《現代漢語方言大詞典》分卷），江蘇教育出版社，1993 年。
- 李榮主編：《現代漢語方言大詞典》（綜合本），江蘇教育出版社，2002 年。

每條編碼上方的頁碼均爲《蘇州方言詞典》的印刷頁碼。同一詞形及拼音見於多頁時，合併列出頁碼。另據綜合本核對的六條編碼，同時標明兩書的書名及頁碼。

詞彙表由匿名作者整理，OpenAI Codex 協助辨讀、轉寫及校對。字形和注音仍可能有誤，歡迎附上詞形、原書頁碼及建議改法，供查核修訂。

### 版權聲明

整理者就兩份詞彙表中自己享有的著作權及相關權利，採用 [CC0 1.0 Universal](https://creativecommons.org/publicdomain/zero/1.0/)。此聲明不涉及原輸入方案、單字表及原書權利人的權利。

## 音系及拼音方案

### 聲母

<table>
 <tr>
  <th align="center"> </th>
  <th align="center">清不送氣塞音/塞擦音</th>
  <th align="center">清送氣塞音/塞擦音</th>
  <th align="center">濁塞音/塞擦音</th>
  <th align="center">鼻音/邊音</th>
  <th align="center">清擦音</th>
  <th align="center">濁擦音</th>
 </tr>
 <tr>
  <th align="center">雙脣/脣齒</th>
  <td align="center">p [p] 北</td>
  <td align="center">ph [pʰ] 潑</td>
  <td align="center">b [b] 蔔</td>
  <td align="center">m [m] 摸</td>
  <td align="center">f [f] 夫</td>
  <td align="center">v [v] 舞</td>
 </tr>
 <tr>
  <td rowspan="3" align="center"><b>齒齦</th>
  <td align="center">t [t] 得</td>
  <td align="center">th [tʰ] 脫</td>
  <td align="center">d [d] 奪</td>
  <td align="center">n [n] 諾</td>
  <td align="center"> </td>
  <td align="center"> </td>
 </tr>
 <tr>
  <td align="center"> </td>
  <td align="center"> </td>
  <td align="center"> </td>
  <td align="center">l [l] 勒</td>
  <td align="center"> </td>
  <td align="center"> </td>
 </tr>
 <tr>
  <td align="center">ts [ts] 資</td>
  <td align="center">tsh [tsʰ] 次</td>
  <td align="center"> </td>
  <td align="center"> </td>
  <td align="center">s [s] 絲</td>
  <td align="center">z [z] 字</td>
 </tr>
 <tr>
  <th align="center">齦齶</th>
  <td align="center">c [tɕ] 機</td>
  <td align="center">ch [tɕʰ] 欺</td>
  <td align="center">j [dʑ] 其</td>
  <td align="center">gn [ȵ] 擬</td>
  <td align="center">sh [ɕ] 希</td>
  <td align="center"> </td>
 </tr>
 <tr>
  <th align="center">軟齶</th>
  <td align="center">k [k] 葛</td>
  <td align="center">kh [kʰ] 克</td>
  <td align="center">g [ɡ] 箇</td>
  <td align="center">ng [ŋ] 魚</td>
  <td align="center"> </td>
  <td align="center"> </td>
 </tr>
 <tr>
  <th align="center">聲門</th>
  <td align="center">∅ [ ] 阿</td>
  <td align="center"> </td>
  <td align="center"> </td>
  <td align="center"> </td>
  <td align="center">h [h] 黑</td>
  <td align="center">gh/y/w [ɦ] 合</td>
 </tr>
</table>

### 韻母

|     開口      |      齊齒       |      合口       |       撮口       |
| :-----------: | :-------------: | :-------------: | :--------------: |
|  y \[ɿ\] 絲   |   i \[iⱼ\] 衣   |   u \[u\] 無    |   iu \[yⱼ\] 於   |
|  yu \[ɥ\] 除  |                 |                 |                  |
|  a \[a\] 哈   |  ia \[ia\] 亞   |  ua \[ua\] 娃   |                  |
|  o \[o\] 下   |  io \[io\] 靴   |                 |                  |
| ou \[əu\] 河  |                 |                 |                  |
|  e \[ᴇ\] 愛   |  ue \[uᴇ\] 筷   |                 |                  |
|  au \[æ\] 奧  |  iau \[iæ\] 要  |                 |                  |
| eu \[øʏ\] 歐  |  ieu \[y\] 優   |                 |                  |
|               |  ie \[i\] 煙    |                 |                  |
|  oe \[ø\] 安  |  ioe \[iø\] 淵  |  uoe \[uø\] 碗  |                  |
| en \[ən\] 恩  |  in \[in\] 因   | uen \[uən\] 溫  |  iun \[yn\] 雲   |
|  an \[ã\] 亨  |  ian \[iã\] 陽  |  uan \[uã\] 橫  |                  |
| aon \[ɑ̃\] 昂  | iaon \[iɑ̃\] 旺  | uaon \[uɑ̃\] 黃  |                  |
| on \[oŋ\] 翁  | ion \[ioŋ\] 雍  |                 |                  |
| aeq \[aʔ\] 鴨 | iaeq \[iaʔ\] 俠 | uaeq \[uaʔ\] 劃 | iuaeq \[yaʔ\] 曰 |
| aq \[ɑʔ\] 額  | iaq \[iɑʔ\] 藥  |                 |                  |
| oq \[oʔ\] 惡  | ioq \[ioʔ\] 樂  |                 |                  |
| eq \[əʔ\] 遏  |  iq \[iəʔ\] 一  | ueq \[uəʔ\] 活  |  iuq \[yəʔ\] 穴  |
| er \[əl\] 而  |                 |                 |                  |
|  m \[m\] 嘸   |                 |                 |                  |
|  n \[n\] 唔   |                 |                 |                  |
|  ng \[ŋ\] 魚  |                 |                 |                  |

### 單字調

| 拼音 | 調值 | 調類 |
| :--: | :--: | :--: |
|  1   |  44  | 陰平 |
|  2   | 223  | 陽平 |
|  3   |  51  | 陰上 |
|  4   | 231  | 陽上 |
|  5   | 523  | 陰去 |
|  7   |  43  | 陰入 |
|  8   |  23  | 陽入 |

聲母 \[ɦ\] 後面接韻母 i 或 i 介音時，拼作 yi 或 y- 。後面接韻母 iu 或 iu 介音時，拼作 yu-。後面接韻母 u 或 u 介音時，拼作 wu 或 w-。其餘情形拼寫爲 gh。

韻母 i 和韻母 ie 在資料中多記爲 \[i\] 和 \[iɪ\]。但在現存的口音中，i 韻有擦化而 ie 韻無，二者實際爲擦化與不擦化的對立。各類資料也對此有說明，故本處據實際口音記作 \[iⱼ\] 和 \[i\]。iu 韻和 ioe 韻同理記作 \[yⱼ\] 和 \[y\]。

## [安裝方法](https://ngli.github.io/安装方法/安装方法.html)

- [Windows](https://ngli.github.io/安装方法/Windows.html)（[視頻](https://www.bilibili.com/video/BV1qb411L7xt)）
- [macOS](https://ngli.github.io/安装方法/macOS.html)
- [Linux](https://ngli.github.io/安装方法/Linux.html)
- [Android](https://ngli.github.io/安装方法/Android.html)
- [iOS](https://ngli.github.io/安装方法/iOS.html)

## [使用](https://ngli.github.io/使用/使用.html)

- [模糊音](https://ngli.github.io/使用/模糊音.html)
- [輸入提示](https://ngli.github.io/使用/输入提示.html)
- [反查](https://ngli.github.io/使用/反查.html)
- [自定義短語](https://ngli.github.io/使用/自定义短语.html)

## 拼音教程

https://www.bilibili.com/video/BV1gp411d7ct

https://www.bilibili.com/video/BV16x411B71T

## 參考資料

- 汪平：《标准苏州音手册》，齐鲁书社，2007
- 汪平：《苏州方言研究》，中华书局，2011
- 叶祥苓：《苏州方言志》，江苏教育出版社，1988
- 张家茂，石汝杰：《苏州市方言志》，1987
- 翁寿元：《无锡、苏州、常熟方言本字和词语释义》，苏州大学出版社，2014
- 李军：《苏州方言字书〈乡音字类〉简介及同音字汇》，语言学论丛（第三十四辑），2006
- 丁邦新：《一百年前的苏州话》，上海教育出版社，2003

## 字詞查詢

https://www.wugniu.com/

## 鳴謝

- [Rime](https://rime.im/)
- [Trime](https://github.com/osfans/trime)
- [iRime](https://github.com/jimmy54/iRime)
- [「仓」输入法](https://github.com/imfuxiao/Hamster)
- [fcitx5-rime](https://github.com/fcitx/fcitx5-rime)
- [fcitx5-android](https://github.com/fcitx5-android)

## 聯繫

蘇白學堂：

- QQ羣：967512108
- bilibili：[苏白学堂](https://space.bilibili.com/124689905)
- 微信公衆號 / 抖音號：class_sz
- 小紅書號：2620155834

[吳語學堂](https://www.wugniu.com/)：

- QQ羣：955201855
- 微信公衆號 / 抖音號 / 小紅書號：wugniu_com
- 微博：[吴语学堂微博](https://weibo.com/u/6541762299)
