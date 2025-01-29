- キューブが常に移動していて、柱と重なると透けるようなエフェクトがかかるようです。ステンシルバッファを使っているのかな  
<img width="253" alt="スクリーンショット 2025-01-29 12 52 51" src="https://github.com/user-attachments/assets/3e2c6726-d6ec-41e0-983a-30eb7edecd9c" />  

- URPではPipelineアセットで描画に関することを管理するみたい。今まではカメラとかSettingsにあったものがこっちに移行した感じかな  
<img width="453" alt="スクリーンショット 2025-01-29 12 56 23" src="https://github.com/user-attachments/assets/4418e4ec-dfb6-44cd-b8a7-509e73439734" />  

- Pipelineで設定できることとして、Renderingという項目があり、これをRenderDataというもので色々せっているみたい  
<img width="453" alt="スクリーンショット 2025-01-29 12 58 22" src="https://github.com/user-attachments/assets/e45c7c5e-3f33-4e1d-9d1c-0c208b6740a9" />  
<img width="453" alt="スクリーンショット 2025-01-29 13 02 53" src="https://github.com/user-attachments/assets/feeca3af-2686-47dc-a357-03e7d2c3f4d1" />  

- そして、RenderDataにはRenderFeatureなるものがあり、ここRender Objectsを追加していくことで、任意のタイミングで処理を追加したり、色々できるみたいです。なので、ここで遮蔽物に関する処理を実装しているみたいです  
<img width="453" alt="スクリーンショット 2025-01-29 13 07 50" src="https://github.com/user-attachments/assets/46b0b2ac-a88b-42a6-ba08-4a6daea464d5" />  

- サンプルのRenderData>RenderOjectsを見るとなにか追加されていますね。どうやらここでは、Opaque(不透明)な描画順のNotingレイヤーのオブジェクトに対して、Overridesの処理が実行されると。
- Overridesでは、DpethTestをGreaterにしている。これは、キューブの前に遮蔽物があると深度値で表すとキューブ（1.0）で遮蔽物（0.1）のような感じで、深度値がキューブのほうが高くなることを利用して、遮蔽物を検知して描画しているみたい  
<img width="453" alt="スクリーンショット 2025-01-29 13 20 29" src="https://github.com/user-attachments/assets/2ccf1204-5454-4a8a-abf7-419b0446e610" />  

- 実はこのままだと画像のように、Player間のオブジェクトでもエフェクトが発生してしまうので直したい  
<img width="108" alt="スクリーンショット 2025-01-29 15 54 47" src="https://github.com/user-attachments/assets/68f98ba7-4e08-4640-9f1d-1b10c3114544" />  

1. まず、LayerMaskで映らないようにします    
<img width="413" alt="スクリーンショット 2025-01-29 16 05 47" src="https://github.com/user-attachments/assets/6eebec3e-1352-4e7f-9b91-6fe7a9aaf42f" />  

2. デプスバッファを書き込まないで、深度値比較でエフェクトを描画する。これで、隠れているところだけ、エフェクトが表示される    
<img width="413" alt="スクリーンショット 2025-01-29 16 14 49" src="https://github.com/user-attachments/assets/e0ae0860-e16a-41ea-8f62-c5fd16786656" />
<img width="108" alt="スクリーンショット 2025-01-29 16 04 49" src="https://github.com/user-attachments/assets/e82f9708-fba9-4e9f-9500-3885d6c903fa" />  

3. 普通に書き込む。これでエフェクトを書き込み後、普通にキューブを描画することで、破綻を防ぐ。なので、描画の順番が重要で、全部書き込み＞エフェクトだとエフェクトが上書きするように書き込むため、破綻してしまう      
<img width="413" alt="スクリーンショット 2025-01-29 16 14 57" src="https://github.com/user-attachments/assets/44745c75-8cac-4ad4-a05f-77149f233f8b" />
<img width="108" alt="スクリーンショット 2025-01-29 16 05 21" src="https://github.com/user-attachments/assets/7f078b01-bfb2-41b9-bf56-bb4fcc6f5c22" />  

- ちなみに深度値を書き込んだままにすると、このようになります。これは、エフェクトが深度が、その後書き込む通常の描画でZTestを通過してしまい、通常の描画の結果が上書きされることで起こってしまいます  
<img width="108" alt="スクリーンショット 2025-01-29 16 05 11" src="https://github.com/user-attachments/assets/8cd4763c-8b7b-426e-bd33-94ed183b1c0f" />  

