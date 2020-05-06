# 酒モデルの議論

目的：酒モデルが持つカラムと各カラムの型を決める

## カラム

- name:string 酒の名前
- kura:string 蔵
- photo:binary 酒の写真
- product_of:string 作られた都道府県
- taste:int 味。-10~10（味が淡い〜味が濃い）の数値で表す。
- aroma:int 香り。-10~10（香りが低い〜香りが高い）の数値で表す。
- rice polishing rate:int 精米歩合(%)
- tokutei_meisho:string 特定名称（本醸造、吟醸、大吟醸、純米、純米吟醸、純米大吟醸、特別本醸造、特別純米）
- memo:text 備考

