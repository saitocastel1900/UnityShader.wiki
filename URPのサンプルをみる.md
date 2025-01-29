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
