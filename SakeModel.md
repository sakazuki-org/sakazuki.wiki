# 酒モデルの議論

目的：酒モデルが持つカラムと各カラムの型を決める

## dbの設計

| カラム名           | column name      | type          | description                                                                  |
| ------------------ | ---------------- | ------------- | ---------------------------------------------------------------------------- |
| 名前               | name             | string        | 酒の名前                                                                     |
| 蔵                 | kura             | string        |                                                                              |
| 写真               | photo            | binary        |                                                                              |
| 瓶詰め年月         | bindume_date     | datetime      |                                                                              |
| BY                 | brew_year        | datetime      | 西暦で。byが予約語だったら別の名前を考える                                   |
| 作られた都道府県   | todofuken        | string        | 将来的に、蔵名から自動で出したい                                             |
| 味                 | taste_value      |               | 0~10（味が淡い〜味が濃い）の数値で表す                                       |
| 香り               | aroma_value      | integer       | 0~10（香りが低い〜香りが高い）の数値で表す。                                 |
| 日本酒度           | nihonshudo       | integer       |
| 酸度               | sando            | float         |
| 香りの傾向         | aroma_impression | text          | バナナ香とか                                                                 |
| 色味               | color            | string        |
| 味わい             | taste_impression | text          |
| 火入れ状態         | hiire_state      | integer(enum) | 不明、生生、前火入れ、後火入れ、二度火入れ                                   |
| 濁り               | nigori           | string        | なし、おりがらみ、うす濁り、にごり、どぶろく　くらいを表現する               |
| 発泡               | awa              | string        | なし、弱炭酸、強炭酸                                                         |
| 特定名称           | tokutei_meisho   | integer(enum) | なし、本醸造、吟醸、大吟醸、純米、純米吟醸、純米大吟醸、特別本醸造、特別純米 |
| 原料米             | genryomai        | string        |
| 掛け米             | kakemai          | string        |
| 酵母               | kobo             | string        |
| アルコール度       | alcohol          | float         |
| アミノ酸度         | aminosando       | float         |
| 酒の貯蔵を示す言葉 | season           | string        | 新酒、ひやおろし、古酒                                                       |
| 原酒               | is_genshu        | boolean       | 原酒　 or not(加水)                                                          |
| 酛                 | moto             | integer(enum) | 酛の作り方　不明、生酛、山廃、速醸                                           |
| 精米歩合(%)        | seimai_buai      | integer       |
| 濾過               | roka             | string        | 濾過 or 無濾過 or 素濾過　など                                               |
| 絞り               | shibori          | string        | 斗びん取り（雫取り）、あらばしり、なかぐみ、せめ                             |
| 備考               | note             | text          | 魚料理に合いそうとか                                                         |
| 瓶の状況           | bottle_state     | integer       | 未開封、開封済み、無くなった                                                 |
| 価格               | price            | integer       | 未開封、開封済み、無くなった                                                 |
| 開けた日           | opened_at        | datetime      |                                                                            |
| 飲みきった日        | emptied_at      | datetime      |                                                                            |
