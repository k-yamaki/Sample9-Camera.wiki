# カメラを使用する方法
## 初期設定
カメラを使用するには、カメラを使用する権限を表示するための設定が必要です。  
info.plistに、設定する権限のリストを追加します。  
Privacy - Media Library Usage Description　ー　撮影画像を使用します  
Privacy - Camera Usage Description　ー　カメラを使用します  
Privacy - Photo Library Additions Usage Description　ー　アルバムにアクセスします  
Camera.swiftのファイルをコピーします。
## 使用方法
Camera.swiftのCameraクラスを使用して、カメラ機能のON/OFF、カメラ画面の表示、撮影を行います。  
### クラスの定義
@ObservedObject var camera = Camera()
### カメラ機能のON/OFF
self.camera.startSession()で、機能をONにします。  
self.camera.endSession()で、機能をOFFにします。
### カメラ画面の表示
ビューの定義で、カメラビューを設定します。  
CALayerView(caLayer: camera.previewLayer)
### 撮影
self.camera.takePhoto()で、撮影します。  
撮影すると、image変数に画像がセットされます。  
image変数をPublishedしているので、自動的に更新されます。