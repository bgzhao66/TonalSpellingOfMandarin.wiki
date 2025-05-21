# 概述
该拼音方案，在现代汉语拼音的基础上，借鉴了国语罗马字的思想，拟定了一个规则简单、符合直觉、容易掌握的利用拼写表示声调变化的拼音方案；也可作为一种汉语拼音输入法的编码规则使用。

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
5. 在本方案中，轻声，不作明确标示。通常采用一声表示，但也可能以其他声调拼写的形式出现，只是读声时根据需要产生弱读的变音。这种弱读轻声变音，均是构词时产生的，这不会产生混淆的问题。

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
2. 元音<code>eu</code>实际上是单元音，在现代汉语拼音中为<code>ü</code>， 和<code>i</code>和<code>u</code>相同。它们的上声表示，都遵从了半元音字母<code>y</code>和<code>w</code>出现在拼写的前面，作为单元音韵母的拼写一部分，表示该单元音韵母的上声。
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
1. 这其实是由 首元音（<code>i</code>、<code>u</code>、<code>ü</code>）+ 单或多字母元音 形式的。
2. 元音复合韵母的二声，是以半元音<code>y</code>或<code>w</code>开始，通过把首元音的第一个字母替换为对应的半元音形成。
3. 元音复合韵母的三声和四声，均是对应韵母的末尾元音独立构成韵母时的三声和四声的拼写形式。

注意: 这两个半元音<code>y</code>或<code>w</code>，出现在单元音韵母<code>i</code>、<code>u</code>和<code>ü</code>的三声拼写形式的前面时，这时这个单元音韵母的元音，既是首元音同时又是尾元音，它其是唯一的元音；与此同时，而当这两个半元音出现韵母的末尾时，就表示四声了。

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
2. 如果末尾辅音是<code>n</code>或<code>ng</code>,其中的字母<code>n</code>则变成<code>m</code>。这里尾辅音的拼写变化，我们称之为相应尾辅音的四声形式.
3. 特殊地，韵母<code>el</code>的四声，则由其构成元音的四声构成。

注音：辅音出现在韵母末尾或元音末尾表示，声调的变化的拼写形式，读音和其在声母形式读音发生了改变，我门称之为辅音变音，这是涉及的辅音变音包括，<code>r</code>, </code>h</code>, <code>l</code>, 以及当前方案增加的<code>m</code>;类似的现象，在英文等拼写形式中也普遍存在。因此，不应感到意外或突兀。

### 复合元音+辅音复合韵母
| **Final (Base Form)** | **1st Tone** | **2nd Tone** | **3rd Tone** | **4th Tone** |
| --------------------- | ------------ | ------------ | ------------ | ------------ |
| euan (冤)             | euan         | yuan         | euaan        | euam         |
| euen (晕)             | euen         | yuen         | eueen        | euem         |
| ian (烟)              | ian          | yan          | iaan         | iam          |
| iang (央)             | iang         | yang         | iaang        | iamg         |
| iong (雍)             | iong         | yong         | ioong        | iomg         |
| uan (弯)              | uan          | wan          | uaan         | uam          |
| uen (温)              | uen          | wen          | ueen         | uem          |
| uang (汪)             | uang         | wang         | uaang        | uamg         |
| ueng (翁)             | ueng         | weng         | ueeng        | uemg         |

说明：
1. 这其实是由 首元音（<code>i</code>、<code>u</code>、<code>ü</code>）+ 单字母元音 + 尾辅音 形式的。
2. 二声形式，是把首元音的首字母，替换成对应的半元音<code>y</code>或<code>w</code>形成。
3. 三声形式，是把次元音（也是末元音），替换成对应的元音构成韵母的三声形式而形成。
4. 四声形式，是把尾辅音替换成其四声形式；即把其中的字母<code>n</code>替换成<code>m</code>。

## 音节构成

这里仅保留了现代汉语拼音方案里的一个音节构成时，而产生的类似拼写变化规则，即：当声母<code>j</code>、<code>q</code>、<code>x</code>和韵母拼写形式<code>eu</code>相连时，其中字母<code>e</code>省略。其余的拼写形式，均不会在声母和韵母构成音节时，发生特殊的变化。

另外，在当前拼音方案里，韵母可以独立构成音节，而不需要其他的音素辅助。

## 音节连写

当音节连写构词成句时，如果非首音节是由韵母独立构成，那么则需要在该非首音节前面添加字母<code>v</code>；这里的辅音字母，可以视为一种仅标示音节分隔的功能性要素而不参与读音的特殊辅音变音形式。类似于<code>r</code>，可作为标示二声功能性要素，<code>h</code>，作为标示四声功能性要素；不同的仅是<code>v</code>发挥的标示功能性要素，这次起作用在层级不同，这次是在音节分隔方面。在输入法中输入的过程中，音节是连写；有时需要音节分隔机制，引擎才能把音节正确地隔开，不能自动实现，例如：<code>xivan（西安）</code>。

这是为了方便，且出于仅使用拉丁字母表内字符，不使用数字、也不使用符号，表示现代汉语普通话的语音的目标，所以这里采用汉语音素中没有用到的辅音字母<code>v</code>，作为音节分隔的功能性要素。

# 综述
我们通过上面的详细描述和规则解析，可以看到当前拼音针对声调变换，而进行拼写形式变化遵守严格一致而简单的规则，在现代汉语拼音方案基础上，可以通过拉丁字母表内字符充分表示现代汉语的语音。 

因为增加了区分四种不同的声调的能力，在此基础上的拼音输入法， 在拼音长度方面相比较普通拼音方案，平均每字增加了百分之十三左右，但是比普通拼音输入法在单字上重码率降低到原来四分之一、双字词重码率降低到原来十六分之一、三字词重码率降低到原来的六十四分之一，又由于现代汉语以双字和多字词为主，故整体重码率至少降低了一个数量级以上，即使只使用经典的输入法算法机制，也能普遍实现超过当前基于大语言模型的输入法的准确率；并且在以词为单位输入、以及整句中片段局部精确调词等方面，远远优于当前基于普通拼音的大语言模型的输入法。

# 参考资料
1. 中华人民共和国教育部. "[中华人民共和国拼音方案决议](http://www.moe.gov.cn/ewebeditor/uploadfile/2015/03/02/20150302165814246.pdf)(http://www.moe.gov.cn/ewebeditor/uploadfile/2015/03/02/20150302165814246.pdf)", 教育部官方网站
2. Pinyin.info. "[Comparison of Gwoyeu Romatzyh and Other Romanization Systems](https://www.pinyin.info/romanization/compare/gwoyeu_romatzyh.html)(https://www.pinyin.info/romanization/compare/gwoyeu_romatzyh.html)", *Pinyin.info*. 