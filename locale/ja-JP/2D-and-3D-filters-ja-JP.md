### 2D/3Dフィルタ
二次元スタック画像の前処理、後処理用に2D/3Dフィルタ関数が実装されています。 UNI-EM上端のドロップダウンメニュー左から四番目のPlugins → 2D/3D Filtersを選択してください。ダイアログが起動します。
1. ダイアログ下段の最上段"Target Folder"に適用したい画像が存在するフォルダを、 "Output Folder"にフィルタ処理後の画像ファイルを保存するフォルダを指定してください。上段中央"Target image"欄に "Target Folder"中の画像が表示されることを確認してください。
2. 上段左の"2D Filter","3D Filter"より適用したいフィルタをドラッグして、右どなりの"Filter Application"にドロップしてください。適用するフィルタが表示されます。複数のフィルタを連続して適用する場合は、さらにフィルタをドラッグ＆ドロップしてください。
3. "Filter Application"欄の各フィルタをクリックすると、下スペースに各フィルタのパラメータが表示されます。必要な結果が得られるようにパラメータを変更してください。
4. "Obtain sample output" ボタンをクリックすると、"Filter Application"各フィルタを適用し、結果を右の"Sample output image" 表示します。所望の結果が得られるまで、フィルタの組み合わせおよびパラメータを変更し、サンプル画像を確認する操作を繰り返してください。
5. 満足のいくフィルタが得られたら、"Execute" ボタンをクリックしてください。"Target Folder"中の各画像に同フィルタを適用して、出力を"Output Folder"に保存します。
6. フィルタ設定を保存したい場合は"Save Parameters"ボタンを、保存したフィルタを読みだしたい場合は"Load Parameters"ボタンをクリックしてください。
7. Normalized ボタンをチェックすると、表示画像の強度が規格化され見やすくなります。

<BR>
<p align="center">
  <img src="Images/Filter.png" alt="Filter" width="650">
</p>
<BR>

