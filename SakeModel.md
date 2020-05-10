# 酒モデルの議論

目的：酒モデルが持つカラムと各カラムの型を決める

## dbの設計

| カラム名           | column name      | type     | description                                                            |
| ------------------ | ---------------- | -------- | ---------------------------------------------------------------------- |
| 名前               | name             | string   | 酒の名前                                                               |
| 蔵                 | kura             | string   |                                                                        |
| 写真               | photo            | binary   |                                                                        |
| 登録年月日         | touroku          | datetime | Sakazukiに登録した日                                                   |
| (option)瓶詰め年月 | bindume          | datetime |                                                                        |
| (option)BY         | by               | datetime | 西暦で。byが予約語だったら別の名前を考える                             |
| 作られた都道府県   | product_of       | string   | 将来的に、蔵名から自動で出したい                                       |
| 味                 | taste_int        |          | 0~10（味が淡い〜味が濃い）の数値で表す                                 |
| 香り               | aroma_int        | integer  | 0~10（香りが低い〜香りが高い）の数値で表す。                           |
| 日本酒度           | sake_metre_value | integer  |
| 酸度               | acidity          | integer  |
| 香りの傾向         | aroma_text       | text     | バナナ香とか                                                           |
| 色味               | color            | string   |
| 味わい             | taste_text       | text     |
| (option)生詰め     | is_namadume      | boolean  |
| (option)生貯蔵     | is_namacho       | boolean  |
| (option)濁り       | nigori           | string   | なし、おりがらみ、うす濁り、にごり、どぶろく　くらいを表現する         |
| (option)発泡       | awa              | string   | なし、弱炭酸、強炭酸                                                   |
| 特定名称           | tokutei_meisho   | string   | 本醸造、吟醸、大吟醸、純米、純米吟醸、純米大吟醸、特別本醸造、特別純米 |
| 原料米             | genryoumai       | string   |
| (option)掛け米     | kakemai          | string   |
| 酵母               | koubo            | string   |
| アルコール度       | alcohol          | integer  |
| (option)アミノ酸度 | amino_acid       | integer  |
| 酒の貯蔵を示す言葉 | aged             | string   | 新酒、ひやおろし、古酒                                                 |
| 原酒               | is_genshu        | boorean  | 原酒　 or not(加水)                                                    |
| 酛                 | moto             | string   | 酛の作り方　生酛　山廃　速醸                                           |
| 精米歩合(%)        | rice_polishing   | integer  |
| 濾過               | roka             | string   | 濾過 or 無濾過 or 素濾過　など                                         |
| 絞り               | shibori          | string   | 斗びん取り（雫取り）、あらばしり、なかぐみ、せめ                       |
| memo               | 備考             | text     | 魚料理に合いそうとか                                                   |
| id | id | uniq id | **未追加**、他dbと連携するためのid。いるか？
| 瓶の状況 | ??? | int ? | **未追加**、未開封、開封済み、無くなった

