# 基本API（クラス構成）

CPONは主に以下の3クラスで構成されます。

## cpon
複数の `cpon_object` を保持し、ファイル入出力を担当します。

主な操作：
- `CreateObject(name)`：新規オブジェクトを作成して追加
- `TryCreateObject(name)`：存在すれば取得、無ければ作成
- `GetObjectPtr(name)`：オブジェクトのshared_ptr取得（存在しない場合はnullptr）
- `WriteToFile(path)`：`.cpon` へ出力(拡張子は任意なものを指定可能)
- `LoadFromFile(path)`：`.cpon` から読み込み(拡張子は任意なものを指定可能)
- `WriteToBinaryFile(path)`：`.cponb` へバイナリ出力(拡張子は任意なものを指定可能)
- `LoadFromBinaryFile(path)`：`.cponb` から読み込み(拡張子は任意なものを指定可能)
- `GetObjectCount()`：保持しているオブジェクト数

アクセス：
- `myCpon[index]`：index指定で `cpon_object&`
- `myCpon[name]`：名前指定で `cpon_object&`

## cpon_object
複数の `cpon_block` を保持する単位です（「オブジェクト」）。

主な操作：
- `CreateDataBlock()`：新しいブロックを作成
- `GetDataCount()`：ブロック数
- `GetObjectName()`：オブジェクト名
- `operator[](index)`：ブロックを取得（`std::shared_ptr<cpon_block>`）

## cpon_block
キーに紐づくデータを保持する単位です（「ブロック」）。

保持できる種類：
- 値（string/int/uint/float/double/bool）
- 配列（`array<T>`）
- ネストオブジェクト（object）

主な操作：
- `SetValue(key, value)`：値を設定
- `GetValue<T>(key)` / `GetValuePtr<T>(key)`
- `SetArray(key, vector<T>)` / `CreateArray(key, initialValue, count)`
- `GetArray<T>(key)` / `GetArrayPtr<T>(key)`
- `CreateObject(key)`：ネストオブジェクトを作成して設定
- `AddObject(objectPtr)`：既存オブジェクトを追加
- `GetObject(key)`：ネストオブジェクト取得