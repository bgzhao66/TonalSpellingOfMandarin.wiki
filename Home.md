# 概述
该拼音方案，在现代汉语拼音的基础上，借鉴了国语罗马字的思想，拟定了一个规则简单、符合直觉、容易掌握的利用拼写表示声调变化的拼音方案；作为一种汉语拼音输入法的编码规则使用。

# 拼音规则

## 声母

保持了现代汉语拼音的声母，完全不变。

| **Labials** | **Alveolars** | **Velars** | **Palatals** | **Retroflexes** | **Dentals** | **Sibilants** |
| ----------- | ------------- | ---------- | ------------ | --------------- | ----------- | ------------- |
| b (玻)      | d (得)        | g (哥)     | j (基)       | zh (知)         | z (资)      | s (思)        |
| p (坡)      | t (特)        | k (科)     | q (欺)       | ch (蚩)         | c (雌)      |               |
| m (摸)      | n (讷)        | h (喝)     | x (希)       | sh (诗)         |             |               |
| f (佛)      | l (勒)        |            |              | r (日)          |             |               |

## 韵母

通过韵母拼写变化表示四个声调的变化。 一声（阴平），基本采用了现代汉语拼音中不带声调标号的拼音表示；二声（阳平）、三（上声）、四声（去声），分别在一声的拼写方式基础按照统一规则进行变化。

一般原则如下，
1. 现代汉语拼音的不带调号基本形式, 除了<code>er（儿）</code>和<code>ü（迂）</code>分别调整为<code>erl（儿）</code>和<code>eu（迂）</code>, 表示一声。
2. 元音结尾添加<code>r</code>，多字母元音中的**开头**字母<code>i</code>变为<code>y</code>和开头字母<code>u</code>变成<code>w</code>，表示二声。
3. 单字母元音<code>a</code>、<code>o</code>和<code>e</code>双写，<code>i</code>、<code>u</code>和双字母元音<code>eu</code>在前面添加或形变<code>y</code>、<code>w</code>，以及其他元音拼写或衍生的变形，表示三声。
4. 单字母元音结尾添加<code>h</code>，多字母元音中的**结尾**字母<code>i</code>变为<code>y</code>和结尾字母<code>u</code>变成<code>w</code>，以及以辅音<code>n</code>和<code>ng</code>结尾的韵母中的字母<code>n</code>变为<code>m</code>，表示四声。

### 单字母元音韵母
| **Final (Base Form)** | **1st Tone** | **2nd Tone** | **3rd Tone** | **4th Tone** |
| --------------------- | ------------ | ------------ | ------------ | ------------ |
| a (啊)                | a            | ar           | aa           | ah           |
| o (喔)                | o            | or           | oo           | oh           |
| e (鹅)                | e            | er           | ee           | eh           |
| i (衣)                | i            | ir           | yi           | ih           |
| u (乌)                | u            | ur           | wu           | uh           |

说明：
1. 二声，均是在一声拼写形式的末尾增加了字母<code>r</code>.
2. 单字母元音韵母的四声，均以<code>h</code>结尾。

### 双字母元音韵母
| **Final (Base Form)** | **1st Tone** | **2nd Tone** | **3rd Tone** | **4th Tone** |
| --------------------- | ------------ | ------------ | ------------ | ------------ |
| ai (哀)               | ai           | air          | ae           | ay           |
| ei (欸)               | ei           | eir          | ea           | ey           |
| ao (熬)               | ao           | aor          | au           | aw           |
| ou (欧)               | ou           | our          | oa           | ow           |
| eu (迂)               | eu           | eur          | yu           | ew           |

说明：
1. 二声，均是在一声拼写形式的末尾增加了字母<code>r</code>.
2. 元音<code>eu</code>实际上是单元音，在现代汉语拼音中为<code>ü</code>， 和<code>i</code>和<code>u</code>相同。它们的上声表示，都遵从了半元音字母<code>y</code>和<code>w</code>出现在拼写的前面，表示单元音韵母的拼写一部分，表示该单元音韵母的上声。
3. 双字母元音韵母的四声末尾，均以<code>y</code>或<code>w</code>结尾；因为其对应的一声或三声拼写中以字母<code>i</code>或<code>u</code>结尾。
4. 此外，元音<code>ao</code>的一声，没有和三声交换，是为了尽量保持现代汉语拼音方案一致；同时，元音<code>ao</code>和<code>ou</code>的三声和四声的拼写形式，在英文中的读音也和汉语拼音方案对应元音相近。

### 元音复合韵母
| **Final (Base Form)** | **1st Tone** | **2nd Tone** | **3rd Tone** | **4th Tone** |
| --------------------- | ------------ | ------------ | ------------ | ------------ |
| eue (约)              | eue          | yue          | euee         | eueh         |
| ia (呀)               | ia           | ya           | iaa          | iah          |
| ie (耶)               | ie           | ye           | iee          | ieh          |
| iao (腰)              | iao          | yao          | iau          | iaw          |
| iou (忧)              | iou          | you          | ioa          | iow          |
| ua (蛙)               | ua           | wa           | uaa          | uah          |
| uo (窝)               | uo           | wo           | uoo          | uoh          |
| uai (歪)              | uai          | wai          | uae          | uay          |
| uei (威)              | uei          | wei          | uea          | uey          |

说明：
1. 元音复合韵母的二声，均是以半元音<code>y</code>或<code>w</code>开始。
2. 元音复合韵母的三声和四声，均是对应韵母的末尾元音独立构成韵母时的三声和四声的拼写形式。

注意: 这两个半元音出现在，单元音韵母<code>i</code>、<code>u</code>和<code>ü</code>的三声拼写形式前面，因为这时这个单元音韵母的元音，既是首元音同时又是尾元音，因为它是唯一的元音；与此同时，而当这两个半元音出现韵母的末尾时，就表示四声了。

### 单字母元音+辅音复合韵母
| **Final (Base Form)** | **1st Tone** | **2nd Tone** | **3rd Tone** | **4th Tone** |
| --------------------- | ------------ | ------------ | ------------ | ------------ |
| an (安)               | an           | arn          | aan          | am           |
| ang (昂)              | ang          | arng         | aang         | amg          |
| ong (轰的韵母)         | ong          | orng         | oong         | omg          |
| en (恩)               | en           | ern          | een          | em           |
| eng (亨的韵母)         | eng          | erng         | eeng         | emg          |
| el (儿)               | el           | erl          | eel          | ehl          |
| in (因)               | in           | irn          | yin          | im           |
| ing (英)              | ing          | irng         | ying         | img          |

说明：
1. 单字母元音+辅音构成的韵母的二声和三声拼写形式，由其构成元音的二声和三声拼写形式构成。
2. 如果末尾辅音是<code>n</code>或<code>ng</code>,则由字母<code>n</code>变成<code>m</code>.
3. 特殊地，韵母<code>el</code>的四声，则由其构成元音的四声构成。

注音：辅音出现在韵母末尾或元音末尾表示，声调的变化的拼写形式，读音和其在声母形式读音发生了改变，我门称之为辅音变音，这是涉及的辅音变音包括，<code>r</code>, </code>h</code>, <code>l</code>, 以及当前方案增加的<code>m</code>;类似的现象，在英文等拼写形式中也普遍存在。因此，不应感到意外或突兀。

### 复合元音+辅音复合韵母

# 参考资料
1. 中华人民共和国教育部. "[中华人民共和国拼音方案决议](http://www.moe.gov.cn/ewebeditor/uploadfile/2015/03/02/20150302165814246.pdf)(http://www.moe.gov.cn/ewebeditor/uploadfile/2015/03/02/20150302165814246.pdf)", 教育部官方网站
2. Pinyin.info. "[Comparison of Gwoyeu Romatzyh and Other Romanization Systems](https://www.pinyin.info/romanization/compare/gwoyeu_romatzyh.html)(https://www.pinyin.info/romanization/compare/gwoyeu_romatzyh.html)", *Pinyin.info*. 