# Getting Started（導入・最短サンプル）

このページでは、CPONの基本的な利用手順（生成 → 値設定 → 保存 → 読み込み → 参照）を説明します。

## 1. ヘッダのインクルード
```cpp
#include "cpon.hpp"
```

## 2. データを作成して保存する
- `cpon` は複数の `cpon_object` を保持します。
- `cpon_object` は複数の `cpon_block`（ブロック）を保持します。
- `cpon_block` は key-value / array / object を保持できます。

```cpp
cpon myCpon;

// オブジェクト作成
auto person = myCpon.CreateObject("Person");

// 1つ目のブロック
auto block1 = person->CreateDataBlock();
block1->SetValue("Name", std::string("Alice"));
block1->SetValue("Age", 30);

// 配列（Scores）
auto scores = block1->SetArray("Scores", std::vector<int>{85, 90, 95});
scores->push_back(100);

// ネストした object（Address）
auto address = block1->CreateObject("Address");
auto addressBlock = address->CreateDataBlock();
addressBlock->SetValue("City", std::string("New York"));

// 2つ目のブロック
auto block2 = person->CreateDataBlock();
block2->SetValue("Name", std::string("Bob"));
block2->SetValue("Age", 25);
block2->SetArray("Scores", std::vector<int>{80, 88, 92});

// 保存
myCpon.WriteToFile("output.cpon");
```

## 3. 読み込みして参照する
```cpp
myCpon.LoadFromFile("output.cpon");

int objCount = myCpon.GetObjectCount();
std::string objName = myCpon[0].GetObjectName();

std::cout << "Object Count: " << objCount << "\n";
std::cout << "First Object Name: " << objName << "\n";
std::cout << "Data Count: " << myCpon[objName].GetDataCount() << "\n";

// ブロックの参照
std::cout << "Name: " << myCpon[objName][1]->GetValue<std::string>("Name") << "\n";
std::cout << "Age: "  << myCpon[objName][1]->GetValue<int>("Age") << "\n";

// 配列の参照（optional）
auto opt = myCpon[objName][1]->GetArray<int>("Scores");
if (opt) {
    std::vector<int>& scoresRef = *opt;
    for (int s : scoresRef) std::cout << s << " ";
    std::cout << "\n";
}
```

## 4. バイナリ形式の操作 (Binary Operations)

CPONはテキスト形式だけでなく、シリアライズされたバイナリ形式（`.cponb`）をサポートしています。ファイルサイズの削減や、読み込み速度の向上に有効です。

### バイナリファイルへの保存・読み込み
通常のテキスト形式と同様に、ファイルパスを指定するだけで簡単に扱えます。拡張子は `.cponb` が推奨されます。

```cpp
cpon data;
// ... データの構築 ...

// バイナリファイルとして保存
if (data.WriteToBinaryFile("save_data.cponb")) {
    // 成功
}

// バイナリファイルから読み込み
if (data.LoadFromBinaryFile("save_data.cponb")) {
    // 成功
}
```

### メモリ上でのシリアライズ (Serialize / Deserialize)
ネットワーク通信やメモリキャッシュなどで、データを直接バイト列として扱いたい場合に便利です。

```cpp
// cponオブジェクトをバイト配列(std::vector<uint8_t>)に変換
std::vector<uint8_t> buffer = data.Serialize();

// バイト配列からデータを復元
cpon newData;
if (newData.Deserialize(buffer)) {
    // 復元成功
}
```

## 5. 生成される.cponの例
`.cpon` は「ヘッダ → オブジェクトヘッダ → ブロック群」という構造になります。  
詳細は [ファイルフォーマット（.cpon）](File-Format) を参照してください。