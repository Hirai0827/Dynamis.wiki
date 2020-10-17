# About
幾つかの予約語をタグの中で使うことで、例えばシェーダーが再生されてからの時間やカメラからの深度(depth)などを取得することが出来ます。
## Params
| 名前 | 型 | 説明 | 使用可能範囲 |
| -- | -- | -- | -- |
| iTime | float | シェーダー再生時間 | どこでも |
| c | vec3 | 現在のカメラ座標(vec3) | renderタグ内colX,colY,colZのみ |
| r | vec3 | そのピクセルでのレイの方向ベクトル（normalized） | renderタグ内colX,colY,colZのみ |
| d | float | そのピクセルでの物体表面の距離 | renderタグ内colX,colY,colZのみ |
| n | vec3 | そのピクセルでの物体表面の法線ベクトル | renderタグ内colX,colY,colZのみ |
