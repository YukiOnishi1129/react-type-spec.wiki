# 前提

下記ツールをPC端末にinstallしておくこと

https://github.com/YukiOnishi1129/react-type-spec/wiki/%E3%83%84%E3%83%BC%E3%83%AB%E5%B0%8E%E5%85%A5


# 概要

<img width="1129" alt="Screenshot 2025-02-21 at 18 45 54" src="https://github.com/user-attachments/assets/d643c11a-1ea6-466e-b780-af69d59995aa" />



# 手順

## TypeSpecからOpen APIのymlファイルを自動生成

- ルートディレクトリで下記コマンドを実行
```
make gen-open-api
```

[tspファイル](https://github.com/YukiOnishi1129/react-type-spec/blob/main/tsp/main.tsp)をもとにOpen APIのyamlファイルが自動生成される

自動生成されたファイルは[こちら](https://github.com/YukiOnishi1129/react-type-spec/blob/main/tsp/tsp-output/schema/openapi.yaml)


## OpenAPIのymalファイルからフロントエンド用にAPIの型定義ファイルとAPI接続ロジックのコードを自動生成

- ルートディレクトリで下記コマンドを実行
```
make gen-front-api
```
open apiのファイルを元に、フロントエンドのコードが自動生成される

自動生成されたコードは[こちら](https://github.com/YukiOnishi1129/react-type-spec/tree/main/frontend/src/apis/generated)

自動生成された型ファイルやAPIロジックを、既存コードに反映する
https://github.com/YukiOnishi1129/react-type-spec/blob/main/frontend/src/apis/globalAxios.ts
https://github.com/YukiOnishi1129/react-type-spec/blob/main/frontend/src/apis/todo.ts

他にも反映しているところがあるので、サンプルコードを読み解いてください。

## OpenAPIのymalファイルからバックエンド用にAPIの型定義ファイルを自動生成

```
make gen-go-api
```
open apiのファイルを元に、フロントエンドのコードが自動生成される

自動生成されたコードは[こちら](https://github.com/YukiOnishi1129/react-type-spec/blob/main/backend/generated/api/openapi.gen.go)

自動生成された型ファイルやAPIロジックを、既存コードに反映する
https://github.com/YukiOnishi1129/react-type-spec/blob/main/backend/internal/usecase/output/todo_output.go
https://github.com/YukiOnishi1129/react-type-spec/blob/main/backend/internal/interfaces/handler/base_handler.go#L19

他にも反映しているところがあるので、サンプルコードを読み解いてください。

