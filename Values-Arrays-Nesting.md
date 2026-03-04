# 値・配列・ネストの使い方

## 値（Value）
```cpp
block->SetValue("Name", std::string("Alice"));
block->SetValue("Age", 30);

auto name = block->GetValue<std::string>("Name");
auto age  = block->GetValue<int>("Age");
```

## 配列（Array）
```cpp
// 一括設定
block->SetArray("Scores", std::vector<int>{85, 90, 95});

// 参照を取得して編集（返り値は vector<T>*）
auto scores = block->SetArray("Scores", std::vector<int>{85, 90, 95});
scores->push_back(100);

// 取得（optional）
auto opt = block->GetArray<int>("Scores");
if (opt) {
    std::vector<int>& ref = *opt;
    ref.push_back(99);
}
```

## ネストオブジェクト（Object）
```cpp
auto address = block->CreateObject("Address");
auto addressBlock = address->CreateDataBlock();
addressBlock->SetValue("City", std::string("New York"));
```