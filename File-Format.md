# ファイルフォーマット（.cpon）

## 全体構造
CPONファイルは以下の順で構成されます。

1. ファイルヘッダ（`#ObjNum : N`）
2. オブジェクトヘッダ（`ObjectName[BlockCount]{Hints}:`）
3. ブロックデータ（複数行、必要に応じてインデント）
4. 次のオブジェクト…

## ファイルヘッダ
```cpon
#ObjNum : 2
```
- `ObjNum` はファイルに含まれるオブジェクト数です。

## オブジェクトヘッダ
```cpon
Users[2]{Id:int,Name:string,Roles:array<string>,Contact:object}:
```

意味：
- `Users`：オブジェクト名
- `[2]`：ブロック数
- `{...}`：Hints（キーと型の宣言）
- `:`：ヘッダ終端

## ブロックデータ
```cpon
Id:1
Name:Alice
Roles:[2]editor, user
Contact[1]{Email:string,Phone:string}:
  Email:alice@example.com
  Phone:+123456789
```

- 値は `Key:Value`
- 配列は `Key:[N]v1, v2, ...`
- ネストオブジェクトは `Key[BlockCount]{Hints}:` の後に、インデントされたブロック内容が続きます