# 酒モデルの議論

目的：酒モデルが持つカラムと各カラムの型を決める

## カラム

- 酒の名前:string
- 蔵:string
- 酒の写真: binary
- 登録年月日:datetime
- (option)瓶詰め年月: datetime
- (option)BY:datetime 西暦で
- product_of 作られた都道府県:string、将来的に、蔵名から自動で出したい
- taste:int 味。0~10（味が淡い〜味が濃い）の数値で表す。
- aroma:int 香り。0~10（香りが低い〜香りが高い）の数値で表す。
- 日本酒度:int 
- 酸度:int
- 香りの傾向（バナナ香とか）:text
- 色味:string
- 味わい: text
- (option)生度合い: booleanのペア
- (option)濁り:なし、おりがらみ、うす濁り、にごり、どぶろく　くらいを表現する
- (option)発泡:なし、弱炭酸、強炭酸
- tokutei_meisho:string 特定名称（本醸造、吟醸、大吟醸、純米、純米吟醸、純米大吟醸、特別本醸造、特別純米）
- 原料米
- (option)掛け米
- 酵母
- アルコール度
- (option)アミノ酸度
- 酒の貯蔵を示す言葉（新酒、ひやおろし、古酒）
- 加水　（原酒　 or not）
- moto: string 酛の作り方　生酛　山廃　速醸
- rice polishing rate:int 精米歩合(%)
- 濾過 or 無濾過 or 素濾過　など　: string
- 絞り: 斗びん取り（雫取り）、あらばしり、なかぐみ、せめ
- memo:text 備考

