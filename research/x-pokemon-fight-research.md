# X research: viral Pokémon AI anime fights + shared prompts (Dec 20, 2026, ~6:30pm ET)

Source: public X connector (search_posts_all / get_posts_by_ids), ~22 read calls. Raw dumps saved beside this file (xresearch_*.json, xarticle_*.txt).

## 1. Best viral Pokémon AI anime fight posts

| Post | Likes / views | Model / stack | Clip |
|---|---|---|---|
| @GlitchyMagic_ — Gengar vs Mewtwo — https://x.com/GlitchyMagic_/status/2132869869096120777 | 4,670 / 306,490 | Kling 4.5 | 30s, Gengar clones, Mewtwo charge-up; no prompt shared |
| @simtaxomax — **Rayquaza vs Deoxys** — https://x.com/simtaxomax/status/2133984380079280628 | 3,729 / 470,099 | GPT-6.3 Astra (storyboard/director) + Kling 4.5 on Higgsfield | 55s (>45s cap, so multi-segment). Close-quarters meteor brawl, Deoxys surf-rides Hyper Beam on a psychic blade, Mega Rayquaza, split-screen finale. Replies complain "deoxys stayed in one form the whole fight ? trash u needed a better prompt" — forms were NOT shown. No prompt shared; says BTS "soon". |
| @Chengzilhy — Ditto vs Mew(two) "No Limits" — https://x.com/Chengzilhy/status/2133566250689364004 | 3,738 / 175,490 | not disclosed (profile lists Higgsfield, Pollo, PixVerse) | 49s 4K; squash/stretch, breathing cutaway (white bird), Itano-circus barrage, emotional ending |
| @XMonetizationC_ — Greninja vs Lucario — https://x.com/XMonetizationC_/status/2133220439954723201 | 1,459 / 121,525 | Kling 4.5 on FlovaAI | 45s; no prompt |
| @Aish2004Gupta — Mega Charizard X vs Mega Rayquaza — https://x.com/Aish2004Gupta/status/2134186821743722772 | 1,103 / 40,121 | Kling 4.5 | 44s; no prompt |
| @Arvin010717 — Lopunny vs Gardevoir — https://x.com/Arvin010717/status/2134517651728916826 | 1,357 / 58,960 | Kling 4.5 (Higgsfield Anime Studio) | Pokémon battle series, several posts/day |
| @Arvin010717 — Butterfree vs Venomoth — https://x.com/Arvin010717/status/2134555903705710715 | 1,273 / 59,320 | Kling 4.5 | series |
| @Arvin010717 — Gengar vs shiny Mega Gengar — https://x.com/Arvin010717/status/2133939089300988024 | 521 / 20,793 | Kling 4.5 | series; no prompt in replies |
| @anonmedia7 — Giratina vs Arceus — https://x.com/anonmedia7/status/2134366219163623768 | 781 / 38,727 | Kling 4.5 | 45s: "Shadow Force breaks Protect → Origin Forme → 18-Plate Judgment → decoy dive clash" (canon-move storyboard) |
| @nanyuan0412 — no-trainer Pokémon fight — https://x.com/nanyuan0412/status/2132996917915529344 | 788 / 30,908 | Kling 4.5 Preview | 40s, "No waiting turns" |
| @iam_mian7 — Mewtwo vs Mew — https://x.com/iam_mian7/status/2133531765046403307 | 447 / 53,307 | Kling 4.5 Preview (Flovaai) | 40s |
| @Chengzilhy — Gengar vs Snorlax — https://x.com/Chengzilhy/status/2134216881980813602 | 427 / 13,456 | GPT-6.3 Astra + Kling 4.5 | 52s; shares the Astra *starting* prompt |
| @Mr__Keven — Greninja vs Lucario — https://x.com/Mr__Keven/status/2133277696478351457 | 429 / 25,465 | Kling 4.5 (FlovaAI) | 45s |
| Charizard vs Greninja ~3:50 (Bilibili 时命AIGC) | — | Kling 4.5 | per Grok replies: multiple ~45s clips from detailed prompts, often start/end frames, stitched |
| @NyxNovaVA — Groudon vs Kyogre — https://x.com/NyxNovaVA/status/2133134474041004052 | 4 / 191 | Kling 4.5 | 30s; **full prompt in reply** (Pokémon Generations style lock) |
| 南鸢 nuyoah — Gengar vs Mewtwo (forest) | — | Kling 4.5 Preview via Renoise | prompt reposted verbatim by Grok: https://x.com/grok/status/2132912030155690185 |

No Palkia AI fight posts found on X (queries for palkia/dialga + kling/seedance/astra returned nothing relevant).

## 2. Breakdown articles (workflows)
- @BaoDou3772 on simtaxomax Rayquaza vs Deoxys: https://x.com/BaoDou3772/status/2134211438642409621 (full text: xarticle_2134211438642409621.txt)
  - Astra = "director brain" (multi-shot storyboard, multi-thousand-char director prompt, video review); Kling 4.5 = animation + audio.
  - 55s = multi-segment (>45s cap). Story beats: meteor hatch → close-quarters meteor brawl (bite, slam into meteor, throw, blade splits meteor) → Hyper Beam + cutaway to kids on Earth watching through a telescope → Deoxys surfs along the beam → Mega evolution → final charge + symmetric split-screen.
- @BaoDou3772 on Chengzilhy Ditto: https://x.com/BaoDou3772/status/2133940988154716371 (xarticle_2133940988154716371.txt)
  - 5 steps: rhythm shot list (12–15 shots) → lock keyframes with image model (start+end frames for hard transitions like transformations) → generate 2–4s segments per shot → speed-ramp edit + insert breathing cutaway → BGM + layered foley.
  - Color-code each fighter so the viewer never confuses them; keep the arena simple (sky/clouds/moon) after a 5s establishing beat.
- @Arvin010717 Kling 4.5 guide (the "叼毛" article): https://x.com/Arvin010717/status/2132812405474500880 (xarticle_2132812405474500880.txt)
  - Kling 4.5 is extremely "image-hungry": the first frame sets the style ceiling for all 45s → make a poster-grade first frame (he uses Midjourney v9) with a 5-layer layout: style spec, stage/weather, diagonal two-subject extreme perspective, compressed gap between fighters, palette; no split-screen/borders.
  - First line of the video prompt: "strictly use the provided image as the first frame and the only reference for character design, art style, lighting, line texture and scene".
  - Fight = write a full **action chain inside each 1–1.5s shot**: wind-up/trajectory + camera → contact deformation + through-body shock ring → 2–3 frame freeze + B/W or negative impact frames → knockback physics + environment destruction → inertia braking/counter. No empty adjectives ("colossal", "earth-shattering"). One action chain per shot; ~32 shots for 45s in 5 acts.
  - Separate each fighter's energy color system strictly (never bleed).
  - Frame-rate contrast: on-threes for wind-up → on-twos normal → on-ones 24fps at impact; 0.3s negative-silence frame + 4-frame impact series (pencil-draft / B-W / neon).
  - Use visual-descriptor names instead of IP names in the video prompt; first frame carries identity.
  - Write the prompt with a high-reasoning model (GPT-6.3 high / Astra); design one "spectacle spine" for the whole piece.
  - Full 32-shot prompt posted in the thread: https://x.com/Arvin010717/status/2132813942150054021 (below).

## 3. Verbatim shared prompts

### 3a. @Arvin010717 — full 45s / 32-shot Kling 4.5 prompt (Chinese), https://x.com/Arvin010717/status/2132813942150054021
```
提示词补充：

严格以提供的图片作为视频第一帧以及唯一角色造型、美术画风、光影色彩、线条质感与场景参考。创作一段45秒、32个分镜的高预算日本剧场版纯2D手绘动漫奇幻萌兽对决动画短片。

【全局画风与动漫作画总律】

100%继承首帧原有的角色设计与手绘动漫质感。画面左侧黄色小兽与画面右侧蓝色小兽为全片唯一主角，严格保持首帧两只小兽各自的五官、耳朵、身体比例、尾部结构、毛发颜色、面部纹路与体型差异，所有角度均以首帧为角色造型依据。

高预算日本剧场版纯2D逐帧手绘极限作画，全手绘背景旋转动画（Haikei Douga）、高弹性手绘赛璐璐角色动画、极具生命力的原画笔触与自然线条抖动。全程锁定首帧的高亮晴空蓝、逆光纯白积云、金黄色暖光、深邃钴蓝、冰青色电弧与漆黑火山玄武岩的色彩关系。

精准继承首帧细腻而富有变化的轮廓墨线、二阶刀切硬边赛璐璐着色、受光侧暖金彩色描线（Iro-trace）、手绘干笔飞白速度笔触、水粉厚绘天空、逆光毛发边缘溢光、二次元摄影柔光漫射（Anime Satsuei para-glow）、高亮四角十字星芒、画面边缘棱镜色散与局部彩虹折射。

帧率采用极致反差调度：起手蓄势使用一拍三硬朗抽帧卡点，正常高速交锋使用一拍二，出招对撞瞬间全量切入一拍一24fps满帧作画！精准融入橡皮筋极限挤压拉伸、12mm鱼眼贴脸夸张颜艺、鬼影涂抹帧、无影平涂流体闪避、极端近大远小透视、手绘放射集中线、硬折角锯齿闪电、方形玄武岩碎石、海浪团块飞白作画、0.3秒静默负片蓄力帧与原画铅笔草稿、黑白反转、霓虹纯色三合一冲击帧。

黄色小兽的力量以柠檬黄锯齿闪电、暖金色流光、纯白星芒与锐利折线运动轨迹表现；蓝色小兽的力量以冰青色电弧、钴蓝速度残影、强烈空气压缩白环与夸张弹性体术表现。双方能量色彩独立，所有动作具有清晰的起势、接触、形变、回弹与环境反馈。

【第一幕 00s–09s｜首帧极限初撞 · 怪力与闪电（7镜）】

- 镜头01（00.0–01.2s｜12mm超广角擦礁倾斜全景）：完全承接首帧画面，首帧即动！左下方黄色小兽贴着湿润的黑色火山礁石高速向右上方冲刺，右上方蓝色小兽保持首帧凌空俯冲姿态迎面扑下。两者之间的空气被猛烈挤压，近景水花向左右斜向撕开，悬浮玄武岩方块快速翻滚，镜头沿首帧对角线方向猛然推进，双方距离瞬间缩短！

- 镜头02（01.2–02.5s｜高速旋身对撞特写·3帧顿帧）：黄色小兽在即将接触前突然蹬地旋身，尾部包裹耀眼银白与金黄色电光，在极度夸张的扇形涂抹帧中划出一道巨大圆弧，迎面撞上蓝色小兽交叉格挡的双臂！双方身体在接触瞬间产生强烈橡皮筋挤压形变，冻结3帧，接着爆闪2帧带红蓝辅助线的原画铅笔草稿，环形白色气浪将脚下海水轰然推开！

- 镜头03（02.5–03.5s｜12mm曲面鱼眼贴脸颜艺大反转）：镜头突然贴近蓝色小兽鼻尖，它的大耳朵被迎面风压吹向后方，脸颊产生水波般的弹性震颤，原本紧绷的表情突然变成夸张咧开嘴角的顽皮狂笑，黑亮眼睛闪过一道冰蓝十字星芒，双臂肌肉瞬间绷紧，周身冰青色电弧猛烈炸开！

- 镜头04（03.5–04.2s｜黄色小兽瞳孔微表演极特写）：黄色小兽双耳刷地笔直竖起，眼睛从惊讶迅速切换为认真，黑色瞳孔猛缩成针尖大小并高频微颤，脸侧迸射数颗炽热金色电花，额前毛发受到静电影响微微竖起。

- 镜头05（04.2–05.5s｜双彗星弹射全景硬切）：双方同时被第一轮碰撞弹开数十米，落地瞬间像压扁的橡皮球般极限压低身体蓄势，一拍三短暂停顿，下一帧直接抽掉过渡弹射拉成金黄闪电流光与钴蓝高速残影再次迎面碰撞，脚底炸开两团分层手绘白烟。

- 镜头06（05.5–07.5s｜蓝色小兽多重残影连击近景）：蓝色小兽高速挥舞双臂发动狂风骤雨般的连续进攻，同一画面同时画出八道半透明钴蓝手臂扇形速度重影，每次挥动都伴随空气弯曲与尖锐白色风切线。黄色小兽借助极速脚步化作几道金黄色Z字折线光轨，在密集拳影间连续闪现避开，最后一次仰头闪避时鼻尖距离对方拳头仅剩一粒水珠的距离！

- 镜头07（07.5–09.0s｜椰树干横扫与前景擦镜暗切）：蓝色小兽突然抱起岸边一根被海浪冲倒的粗大椰子树干，腰部极限扭转后猛然横扫！黄色小兽足尖轻点飞来的树干腾空高跃，树干因巨大力量产生满弓般的夸张弹性弯曲，大片翠绿椰叶贴着镜头高速扫过全屏，完成实体黑影擦镜转场！

【第二幕 09s–19s｜冰蓝光弹与无影平涂热带追逐战（7镜）】

- 镜头08（09.0–10.5s｜全手绘背景旋转高速追逐长镜）：画面从翠绿椰叶后方冲出，两只小兽已经化作一金一蓝两道小型流光钻入海湾悬崖后方茂密的热带榕树林与海蚀石柱阵。镜头贴着树干穿行，整片海岸绝壁、棕榈林与湛蓝天际线随全手绘背景旋转动画360度狂野倾斜翻转，阳光穿过叶片产生高速跳动的明暗色块。

- 镜头09（10.5–12.0s｜贴光弹第一人称追击硬切）：蓝色小兽在空中连续翻身，双掌汇聚耀眼的冰青色电光，随即高速抛出一连串冰蓝色与荧光粉色交错的几何星形光弹！镜头紧贴其中一颗高速旋转的冰蓝光弹正后方，顶着满屏放射速度线穿过树木缝隙，迎面追向黄色小兽。

- 镜头10（12.0–13.5s｜无影平涂流体闪避中全景）：瞬间切入极具弹性的无影平涂流体作画，黄色小兽暂时简化全部阴影层次，像一团亮黄色流光橡皮筋球，在丛林巨石与藤蔓之间连续高速弹射折返，身体被拉成长长的黄色弧线与扇形涂抹色块，连续闪过漫天冰蓝光弹，身后树叶被气流卷成巨大的绿色旋涡。

- 镜头11（13.5–14.5s｜锯齿闪电光网拦截特写）：黄色小兽突然在半空倒悬翻身，脸侧金色电流骤然汇聚，两道粗犷锯齿闪电交织成璀璨的棱镜光网迎头展开，将飞来的冰蓝光弹逐颗弹开，数十颗光弹在蓝色小兽周围绽放成绚丽的小型星光烟花。

- 镜头12（14.5–16.0s｜风压皮肉涟漪爆笑特写）：一道擦边而过的金色电流飞掠蓝色小兽脸侧，夸张风压让它毛茸茸的脸颊、鼻尖与两只大耳朵像水波一样向后产生剧烈涟漪震颤（Cheek Distortion），下一秒头顶蓝毛瞬间炸成一团圆滚滚的蒲公英大爆炸头！它愣住半拍，随即恼怒地猛甩脑袋，瞬间恢复首帧发型。

- 镜头13（16.0–17.5s｜高速滚球冲锋压境远景）：蓝色小兽收拢四肢与大耳朵，缩成一颗钴蓝色高速自转的弹性滚球，沿海湾火山陡坡狂飙俯冲，身周爆开三圈半透明同心圆空气压缩激波白环，沿途岩石接连崩成方形碎块，两侧椰树被气流向外吹弯。

- 镜头14（17.5–19.0s｜离地10cm擦地仰拍硬切）：镜头贴着湿润黑沙地以60度极低仰角望向沙滩尽头，黄色小兽突然伏低身体，周身炸出裹挟全身的耀眼炽金电光，四肢蹬地的瞬间黑沙向后呈扇形爆开。在漫天飘浮红扶桑花散景中，黄色小兽化作一颗贴地狂飙的黄金太阳彗星正面迎冲！

【第三幕 19s–29s｜浅海音爆劈浪 · 0.2倍慢放���黑白冲击帧（7镜）】

- 镜头15（19.0–20.5s｜浅海双流光对冲大全景）：一金一蓝两颗高速能量流星贴着松石青绿浅海浪花狂飙对冲，身后在平缓海湾里犁出两道数米高的雪白层叠手绘团块水墙！镜头与海面齐平向后疯狂拉远，前景水珠以极端放大透视连续擦过画面。

- 镜头16（20.5–22.0s｜连续变速微距特写）：黄金雷电与钴蓝滚球在珊瑚浅滩正上方迎面相撞前0.2米，同镜时间骤降至0.2倍极微慢放。无数晶莹海浪水滴悬停半空如珍珠般高频微颤，每一颗水珠中都倒映着双方高速接近的身影，接触中心亮起八角十字纯白星芒，0.6秒后瞬间恢复全速！

- 镜头17（22.0–23.0s｜3帧黑白与霓虹冲击帧硬切）：碰撞瞬间双方身体同时压缩变形，画面连续爆闪三帧纯黑白粗墨正反剪影与冰青色、柠檬黄霓虹纯色反转冲击画，伴随画面边缘彩色通道分离。狂暴冲击波瞬间把整片松石绿海湾从正中间劈开成左右两堵冲天水幕！

- 镜头18（23.0–24.5s｜巨岩方块投掷中景）：蓝色小兽被冲击波弹向悬崖礁石，顺势落地犁出两条深沟稳住身形，双臂猛然伸向地面，竟然凭借惊人怪力从海岸绝壁掀起一整块比自己大十几倍的巨大方形火山黑岩！它原地旋转一圈，将巨岩向半空全力抛出。

- 镜头19（24.5–26.0s｜踩方石折角凌空跳跟拍）：黄色小兽释放一道金色电弧将迎面飞来的巨岩震成数十块方形碎石，随即利用漫天悬浮的岩块作为空中踏板连续高速跳跃。每一次凌空瞬间都摆出极具几何折角张力的定格剪影，双耳与尾部随次级惯性拉出凛冽金边，每踩过一块岩石，岩石便向反方向高速弹飞。

- 镜头20（26.0–27.5s｜360度光轴滚转俯视追击）：镜头绕画面中心光轴做360度流畅滚转，天地与海平线逐帧翻转，倒悬正上方的黄色小兽浑身金电暴走宛如雷霆小太阳，正对准下方火山礁石上蓄势待发的蓝色小兽。两者目光在高速转动画面中始终精准锁定。

- 镜头21（27.5–29.0s｜全局压暗曝光蓄力全景）：双方能量来到临界点，晴空与洁白积云的曝光骤然压暗两档，变为深沉靛蓝色负空间，唯一刺亮全屏的只剩空中金色闪电核心与礁石上冰蓝色能量光辉，整片海湾水面开始向天空升起密密麻麻的水珠！

【第四幕 29s–39s｜终极能量对撞 · 负片静默与绚烂水雾天幕（7镜）】

- 镜头22（29.0–30.5s｜蓝色小兽双掌蓄能近景）：蓝色小兽双膝沉降踩碎玄武岩，两只大耳朵被能量风压吹向身后，双掌在胸前合拢，周围冰青色闪电与深蓝气流疯狂向掌心汇聚，压缩成一颗耀眼的冰青与荧光粉双色螺旋能量球。黑亮眼睛中映出旋转光辉，脚下岩石一块接一块向上漂浮。

- 镜头23（30.5–32.0s｜黄色小兽雷霆龙卷降临特写）：高空之中黄色小兽周身电流沸腾到极限，十余道巨大粗犷的硬折角柠檬黄闪电从洁白云层深处向它汇聚，身体周围形成高速旋转的黄金雷电龙卷。它突然向着下方海岸垂直俯冲，身后拖拽一道贯穿云海的巨大炽金雷霆光柱！

- 镜头24（32.0–33.5s｜火山海湾对称极广角对撞）：苍穹贯下的百丈炽金闪电巨柱与海岸升腾的冰青荧光能量巨浪在海湾正中迎面相撞，画面形成上下对称的巨大双色光幕。海面瞬间向四面八方凹陷，远处几只热带白鸥受到惊动，拍打翅膀四散飞起。

- 镜头25（33.5–34.5s｜0.3秒静默负片蓄力定格）：两股终极能量死死咬合，接触中心逐渐压缩成一颗极亮的白色光点，双方角色面部交替切入极短的发力特写。下一瞬画面骤然切入0.3秒反色负片静默定格帧，漫天闪电浪花、飞旋碎石与声浪一起瞬间凝固！

- 镜头26（34.5–35.5s｜4帧原画草稿＋黑白＋霓虹连环冲击帧）：静默之后瞬间引爆四帧最高规格动画冲击画——第一帧带红蓝辅助线的原画铅笔草稿，第二帧白底黑墨狂草爆发剪影，第三帧黑底纯白放射裂纹，第四帧冰蓝与明黄霓虹反转剪影。整个画框猛烈震颤，边缘棱镜色散达到顶点！

- 镜头27（35.5–37.5s｜多色手绘彩云气柱大远景）：海湾中心轰然绽放一朵融合柠檬黄、松石绿、冰青色与绚丽浅粉色的巨大分层手绘赛璐璐团块彩云气柱，环形压缩气浪横扫海面吹弯成排高大椰林！两只小兽同时被弹向相反方向，在空中失去平衡，四肢与耳朵滑稽地乱晃着连续翻滚，分别掉进沙滩两侧的椰叶堆中。

- 镜头28（37.5–39.0s｜慢速丁达尔余波前景散景）：狂风逐渐平息，天空重新恢复首帧明亮通透的蓝色，柔和二次元摄影漫射溢光与斜射金色阳光穿透海面水雾，一道淡淡彩虹横跨海湾。贴近镜头漂浮着大颗虚焦半透明金色火星、海雾水珠与几瓣缓缓飞舞的红扶桑花瓣。

【第五幕 39s–44s｜爆笑蓬毛和解 · 海湾温馨定格（4镜收束）】

- 镜头29（39.0–40.5s｜蓝色小兽爆笑蓬毛出堆近景）：安静的湿沙滩上，一根倒伏的大椰叶微微一拱，“噗”地钻出蓝色小兽的脑袋——它浑身蓝毛炸成一个比平时大两倍、毛茸茸圆滚滚的蒲公英大蓬毛球，两只巨大耳朵一高一低地耷拉着，脸上挂着几抹可爱沙灰，鼻尖轻轻呼出一小缕白烟，眨巴着乌黑水灵的大眼睛呆呆左右张望。

- 镜头30（40.5–41.5s｜黄色小兽翘尾喘息反打近景）：五步之外平滑的火山礁石上，黄色小兽同样全身炸成毛茸茸的小黄球乖巧坐定，一只耳朵滑稽地蔫耷下来，脸侧微弱地“哔”一声轻闪出一颗可爱小火花。它低头看看自己蓬松到夸张的身体，又抬头看向对面的蓝色毛球，表情瞬间愣住。

- 镜头31（41.5–43.0s｜菠萝与扶桑花互动搞笑特写）：一颗完整的金黄大菠萝从沙坡上滚落到两者之间。蓝色小兽眼睛一亮扑上去抱进怀里，刚准备张嘴，突然发现旁边黄色小兽眼巴巴望着自己。它停顿半拍，狡黠地笑起来，将菠萝分成两半递给对方，随手把身旁一朵鲜红扶桑花插进黄色小兽耳朵边，黄色小兽耳朵好奇地一抖一抖。

- 镜头32（43.0–44.0s｜金色海湾并肩大远景定格）：温柔绚丽的金色阳光洒满风平浪静的珊瑚海湾，并排坐在裂开火山礁石边缘的两道萌物小小背影被柔和逆光镀上暖金轮廓光。蓝色小兽捧着半颗菠萝晃着脚丫，黄色小兽尾巴轻摆冒着微弱幸福的小电星，柔和海浪轻拍黑沙，远处天空的彩虹与层层漂浮的洁白积云缓缓定格收束。

44s–45s：保持最后一幅温馨手绘定格画面，海浪轻轻推进一次，随后画面硬切结束。

【声音与画面纯净度要求】

仅生成高燃又带有可爱反差喜感的剧场版动画级环境音与拟音。热带海浪奔涌涛声与椰林海风呼啸铺底，叠加黄色小兽脆亮电力“滋啦—哔哩哔哩”高频电弧尖啸、尾部高速回旋的清脆金属共鸣、蓝色小兽古灵精怪的短促喉音与冰蓝光弹卡通“啾啾啾”连发声、双臂高速挥动的空气爆鸣、椰树干挥舞呼啸风声、玄武岩方块碰撞的沉闷碎裂声。

第16镜0.2倍慢放时水滴如风铃般叮咚清响，第25至26镜0.3秒完全抽空静音，随后接黑白冲击帧超重低音闪电轰鸣与海浪冲天哗啦声。结尾收于温馨轻缓的沙滩浪花拍岸、两只小家伙满足的轻哼、咀嚼菠萝的清脆声音与一声微弱可爱的“哔—”小电火花轻响。

不配BGM，无人声台词，画面纯净无任何文字、无招式字幕、无分屏边框、无血条UI、无水印Logo。全程保持首帧原有纯2D手绘动漫作画质感、角色身���稳定、身体结构稳定、五官与配色稳定、动作连续自然。
```

### 3b. @NyxNovaVA — Groudon vs Kyogre, Pokémon Generations style lock, 30s, https://x.com/NyxNovaVA/status/2133134741368914140
```
An ultra-high-energy, hand-drawn 2D sakuga sequence for a high-budget Japanese theatrical anime, inspired by the animation in Pokémon Generations, ufotable’s dazzling neon compositing, and Bones’ Norio Matsumoto-style dynamic camera work for colossal three-dimensional elemental battles: clean, sharp hand-drawn cel-animation linework, with multilayered hard-edged cel shading that preserves the highly saturated crimson and sapphire colours, prismatic highlights, and cross-shaped sparkles on the characters in the opening frame. The setting is a richly layered, hand-painted volcanic archipelago where a raging ocean crashes against towering obsidian cliffs, with an erupting volcano beneath scorching sunlight on Groudon’s side and enormous thunderclouds unleashing torrential rain on Kyogre’s side. Both Pokémon begin exclusively in their normal forms, accurately preserving Kyogre’s deep-blue body, white underside and red markings, and Groudon’s crimson armour plates, black grooves and white spikes throughout the first 15 seconds.
The energy surges right at the start, shattering the split-screen borders on either side of the opening frame. The image seamlessly expands into a full, borderless 16:9 view of the volcanic ocean, where Kyogre and Groudon instantly erupt into a breakneck, in-your-face legendary brawl! The virtual camera flies like a drone, whipping around at breakneck speed in 360-degree loops, plunging beneath the ocean surface, weaving between enormous volcanic pillars and bursting through towering waves with ultra-rapid flash cuts. Kyogre is in its element beneath the raging ocean, accelerating like a living torpedo, banking sharply around submerged rock formations before breaching spectacularly and unleashing a devastating Hydro Pump that tears through the coastline. Groudon braces against the torrent, carving enormous trenches into the earth with its feet before retaliating with a thunderous Earthquake that splits the seabed apart. Kyogre narrowly twists through the rising pillars of rock, sweeping an Ice Beam across the battlefield and instantly freezing enormous walls of seawater, only for Groudon to smash straight through the ice with a devastating Hammer Arm and unleash a colossal Eruption. Every collision sends enormous crystalline ice shards, boiling ocean spray, molten embers and Yutaka Nakamura-style geometric, blocky volcanic fragments exploding toward the camera. The first 15 seconds remain entirely in their normal forms.
At exactly 15 seconds, the battle abruptly falls silent as both legendary Pokémon simultaneously undergo a spectacular Primal Reversion. The camera rushes into extreme close-ups of their furious eyes before spiralling violently around their enormous bodies. Kyogre dives into a colossal rotating vortex of brilliant sapphire energy as streams of ancient oceanic power engulf its body, its red markings transforming into radiant golden Alpha symbols, its body deepening into luminous midnight blue and its enormous fins becoming translucent with glowing cyan internal patterns. Simultaneously, Groudon sinks into a violently erupting crater of molten magma, its crimson armour darkening into volcanic red and obsidian black as incandescent golden magma floods through its expanding armour seams, revealing enormous blazing Omega symbols. Their silhouettes expand dramatically inside twin pillars of sapphire and crimson energy before the energy shells violently shatter outward, revealing Primal Kyogre and Primal Groudon in their complete, reference-accurate forms. Primordial Sea and Desolate Land erupt across the battlefield simultaneously, transforming the entire horizon into a catastrophic collision between an endless supernatural monsoon and a scorching volcanic apocalypse. Both Pokémon remain permanently in their fully transformed Primal forms for the remainder of the sequence.
At the climax, Primal Kyogre rockets vertically out of the ocean through hundreds of metres of spiralling seawater, spreading its enormous luminous fins against the lightning-filled sky and summoning an overwhelming constellation of dazzling sapphire Origin Pulse orbs that unleash a barrage of intersecting blue-white energy beams. Primal Groudon answers with an earth-shattering roar, violently driving both claws into the ground and unleashing countless colossal, incandescent, magma-coated Precipice Blades that erupt sequentially from the seabed, splitting the ocean apart and piercing through the incoming beams. The camera races between the ascending volcanic blades and descending energy torrents under extreme fisheye wide-angle distortion, with both titans stretching into wild, hand-drawn smear frames. Primal Kyogre concentrates its remaining Origin Pulse beams into one colossal converging torrent while Primal Groudon summons its largest Precipice Blade directly beneath it. The two signature attacks collide with full force above the boiling ocean, following a brief, deathly silent black-and-white negative-image charge-up, with successive bursts flashing through multiple frames of pure black-and-white ink painting and dazzling neon-inverted impact frames. The resulting cataclysmic shockwave splits the storm clouds, displaces the ocean for miles and obliterates the surrounding volcanic mountains. Amid a sky filled with glowing embers, sparkling seawater and drifting volcanic ash, the two fully transformed primal gods face off in a fateful standoff across the steaming battlefield, their luminous Alpha and Omega markings pulsing as they breathe heavily. Throughout the entire 30-second sequence, the soundtrack consists exclusively of Kyogre’s haunting oceanic cries, Groudon’s deep earth-shaking roars, thunderous elemental collisions and high-octane theatrical-anime symphonic electronic rock that intensifies dramatically during Primal Reversion. No dialogue, no human characters, no narration, no split-screen borders after the opening, no text, no premature transformations, no reverting to normal forms, no static hovering cutouts. Pure hand-drawn 2D animation. No 3D rendering.
```

### 3c. 南鸢 nuyoah — Gengar vs Mewtwo (Chinese), as reposted by Grok https://x.com/grok/status/2132912030155690185
(some characters came back as replacement glyphs �� in the API text)
```
Made with Kling 4.5 Preview (via Renoise) by 南鸢 nuyoah.

Exact prompt (Chinese, shared by the creator):

高预算日本剧场版2D手绘极限高能作画（Sakuga），灵感来自于《宝可梦：世代》剧场版作画、ufotable绚烂霓虹元素摄影合成与骨头社松本宪生式林间立体追逐运镜：干净锐利的手绘赛璐璐线稿，多层硬边赛璐璐上色保留首帧角色身上绚丽夺目的高饱和棱镜炫彩高光与十字星芒，场��为层次丰富的手绘厚涂茂密参天古森林，斑驳林间光束与深邃树影交错。

开场能量暴涨直接震碎首帧左右双卡边框，画面无缝展开为完整无边框16:9茂密原始森林，耿鬼与超梦瞬间在参天巨木间爆发超高速贴脸狂战！虚拟镜头像穿越机一样贴着林地草叶与粗大树干360度极速绕飞急甩、超高频闪切；耿鬼在层层摇曳的森林树影间如鱼得水，无骨骼幽灵躯体夸张橡皮筋挤压拉伸、化作液态黑影钻树突袭、分裂成漫天狂笑幻影围杀；超梦以极速瞬移残影、凌厉鞭尾与狂暴近身念力重击横扫反击，每一次碰撞都将合抱粗的参天古木连根轰断，漫天木屑、翠绿飞叶与中村丰式几何方��碎石迎面扑镜炸开。

战火迅速蔓延吞噬整片森林，耿鬼吞噬林间暗影暴走膨胀为遮天巨口黑紫影魔，喷涌漫天虹彩暗影弹与幽灵紫火席卷树海；超梦破开层层树冠高速拉升，释放板野马戏般的百道炫彩螺旋波导弹与紫白折角锯齿雷暴正面迎击，两道流光从幽暗密林底层一路疯狂对撞轰穿百米树冠冲上林海上空，极端鱼眼广角畸变下双方身形拉成狂野涂抹帧残影。

最高潮耿鬼凝聚璀璨夺目的超巨型虹彩棱镜暗影球，超梦催动撕裂天幕的紫白精神雷暴在森林上空全力相撞——极短的死寂黑白负片蓄力后，连续爆闪多帧纯黑白水墨与绚丽霓虹反转冲击帧，毁灭冲击波压弯万里林海树浪，漫天飘落的发光飞叶与炫彩星尘中双王在断木林间宿命对峙喘息。全程纯神兽咆哮怪笑与高燃剧场版交响电子摇滚配乐，无分屏边框无文字，拒绝3D渲染。
```

### 3d. @Chengzilhy — Gengar vs Snorlax, the Astra "starting prompt" (a storyboard brief, not the Kling prompt), https://x.com/Chengzilhy/status/2134216881980813602
```
GENGAR VS. SNORLAX

45 seconds of Pokémon chaos. 😂

GPT-6.3 Astra + Kling 4.5 for exaggerated anime fight scenes.

A starting prompt:

“Storyboard a Gengar vs. Snorlax fight with extreme squash and stretch, exaggerated facial expressions, dynamic perspectives, and colorful sakuga effects. Keep Snorlax asleep for the first 35 seconds, even as Gengar unleashes his strongest attacks. Everything changes when Gengar steals his food.”
```

### 3e. @BaoDou3772 — reusable first-frame templates from the Ditto breakdown
```
模板 1：高燃对称满月空战（适合高潮段首帧 / 图生视频）
textJapanese theatrical anime film style, sakuga high-budget action frame, 16:9 cinematic wide shot. High above a vast sea of clouds at night with a giant luminous full moon centered in the dark starry sky. Two psychic humanoid creatures clash symmetrically in mid-air: the left fighter emits intense neon pink plasma trails with a tiny derpy dot-eyed smile, the right fighter emits dark violet-blue lightning aura with fierce narrowed eyes. Dynamic speed lines, glowing circular shockwave expanding across the clouds, dramatic rim lighting, ultra-detailed cel-shaded volumetric clouds, 4K.
模板 2：高潮间隙“节奏呼吸”空镜（复刻 00:27 飞鸟神镜头）
textJapanese anime movie cinematography, calm contrast moment during an epic sky battle. A lone white bird gliding across the bright moonlit stratosphere cloud layer in the foreground, wings catching the wind from a huge translucent shockwave dome passing behind it. Far in the deep blue night sky background, two tiny streaks of neon pink and violet light zip past at supersonic speed. Strong sense of scale, crisp depth of field, atmospheric anime lighting.

```

### Did NOT share prompts
@simtaxomax (Rayquaza vs Deoxys), @GlitchyMagic_, @Arvin010717 battle-series posts, @anonmedia7, the FlovaAI Greninja/Lucario and Mewtwo/Mew accounts, @Aish2004Gupta, @nanyuan0412.

## 4. What viral creators do differently from our Palkia vs Deoxys prompt

Our prompt (kling-45s-prompt.txt, 7,895 chars): 6 phases of 7–9s each, each phase packing several moves; heavy adjective stacking; fake form colors ("dark-grey-and-crimson speed silhouette", "pale-yellowish-white-and-crimson" defense form); 5 of 6 phases are beam/torrent/clash; empty deep-space arena with asteroids.

1. **Shot granularity.** Winners write ~30–32 shots × 1–1.5s for 45s, each with ONE action chain. We wrote 6 long phases → Kling averages them into slow beam trades.
2. **Action chains, not adjectives.** Every hit is written as: wind-up → trajectory/camera → contact deformation (arm bends, body arcs/flattens) → 2–3 frame freeze → impact frames → knockback that plows through scenery → braking/counter. Our prompt says "titanic", "colossal", "nuclear" instead of what the bodies do.
3. **Close-quarters first, beams as payoff.** The top Deoxys clip is mostly physical: bite, slam into meteor, throw, blade splits a meteor, Deoxys *surfing along* the Hyper Beam on a psychic blade. Beams appear as spectacle beats, not the fight itself.
4. **Forms are described by silhouette/shape change, anchored to the first frame, never recolored.** Viral prompts say "reference-accurate", "preserve colors", and describe transformations as light-cocoon/particle events (Primal Reversion at exactly 15s; Mega at 0:36). Our prompt literally assigned wrong colors to Speed/Defense forms → knockoff designs. For forms: keep coral-red/teal, describe shape (defense = bulkier domed shield arms; speed = lean streamlined, elongated fin; attack = spiked/extended tentacles) and state "colors unchanged from <<<image_1>>>". Better: lock keyframes per form.
5. **First frame decides the style.** Poster-grade first frame, first line = "strictly use the provided image as first frame and only reference". Ours already says match <<<image_1>>>, but the still itself needs strong diagonal perspective and a readable arena.
6. **Arena with landmarks and scale.** Winners use meteor belts, stratosphere over Earth, ground cutaways (kids watching through a telescope), clouds/moon. Pure black space kills speed perception.
7. **Single 45s vs segments.** Several viral pieces are multi-segment (55s Rayquaza/Deoxys, 3:50 Charizard/Greninja stitched from ~45s clips with start/end frames). The Ditto breakdown generates 2–4s per shot and edits. Arvin's method is one 45s pass of 32 shots. Either way, the shot list is the unit.
8. **Director model.** simtaxomax and Chengzilhy use GPT-6.3 Astra to storyboard, then Kling 4.5.
9. **Rhythm.** Insert a 1–1.5s breathing cutaway or slow-mo (0.2x) before a big collision; 0.3s negative silence → impact-frame burst; end on a held poster frame.
10. **Color separation.** Each fighter gets its own energy palette and the prompt repeats those color anchors every shot (Deoxys: orange/violet psychic; Palkia: magenta spatial + pearl white).

## 5. Suggested structure for the redo (derived, not copied)
- First line: strictly use <<<image_1>>> as first frame and only reference for designs, style, colors.
- Style lock (1 short paragraph): Pokémon Generations-style theatrical 2D, clean ink, hard cel shadows, impact frames.
- Fighters: fixed labels, fixed colors (Deoxys coral-red/teal in EVERY form), shape-only form changes.
- Arena: low orbit over Earth's curved horizon + dense meteor field + drifting debris for parallax.
- 5 acts, ~30 shots of 1.2–1.5s, each: camera + wind-up + contact deformation + freeze + impact frames + knockback through meteors + counter.
- Mostly physical: Palkia claws/Spatial Rend crescent that slices space like glass, bends Deoxys's attack back through curved space, compresses distance to appear point-blank, rift teleport; Deoxys whip/regenerate tentacles, mid-combo switches Defense → Speed → Attack → Normal, Psycho Boost as one payoff.
- One slow-mo pre-collision beat, one 0.3s negative silence + impact burst, final held frame.
