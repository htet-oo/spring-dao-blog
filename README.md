# Spring DAO Blog

日本語 | [English](README.en.md)

JavaとSpring Frameworkで開発した、ブログ管理Webアプリケーションです。

Spring MVC、Spring Security、Hibernate、MySQL、JSP、JSTLを使い、Controller → Service → DAO の3層構造で設計しました。ユーザー管理、認証・認可、ブログ投稿の管理、メールによるパスワード再設定、入力チェック、プロフィール画像のアップロード、検索、Excel出力の機能があります。

## デモ

**[デモ動画を見る（2分48秒）](https://drive.google.com/file/d/1ztkML6-Fw7Bpvos8hyWWZaYHSGxrQYm4/view?usp=sharing)**

動画では次の内容を確認できます。

- ログインと、認証に失敗したときのエラーメッセージ
- パスワード再設定：メールアドレスの入力、再設定メールの受信、新しいパスワードの設定
- プロフィール画像付きのユーザー登録
- ユーザーの編集・削除
- ユーザー検索
- ユーザー一覧のExcel出力
- ブログ投稿の作成・編集・削除・検索

## 主な機能

### 認証・認可

- Spring Securityによるログイン・ログアウト
- ロールによるアクセス制御（AdminとUser）
- BCryptによるパスワードの暗号化
- メールによるパスワード再設定（再設定用トークンを使用）

### ユーザー管理

- ユーザーの登録・編集・削除
- ユーザー検索
- プロフィール画像のアップロードと表示
- ロールの割り当て
- ユーザー情報のExcel出力

### ブログ投稿管理

- 投稿の作成・閲覧・編集・削除
- 投稿の検索
- 特定のユーザーの投稿の表示
- 投稿の所有者管理：ユーザーは自分の投稿のみ管理可能

### 入力チェック

- Bean Validationによるフォームの入力チェック
- 必須項目のチェックとエラーメッセージの表示

## 使用技術

| 分類 | 技術 |
| --- | --- |
| バックエンド | Java 17、Spring Framework 5.3、Spring MVC、Spring Security 5.8、Hibernate ORM、Hibernate Validator |
| データベース | MySQL 8.0 |
| フロントエンド | JSP、JSTL、HTML5、CSS3、Bootstrap |
| ツール・ライブラリ | Eclipse、Apache Maven、Apache Tomcat、Git、GitHub、Lombok、Apache POI、JavaMail、MySQL Connector/J |

## アーキテクチャ

表示、業務処理、データアクセスの役割を分けるため、レイヤードアーキテクチャを採用しました。

```text
Browser
   |
   v
Controller層
   |
   v
Service層
   |
   v
DAO層
   |
   v
Hibernate / JDBC
   |
   v
MySQL
```

| 層 | 役割 | クラス例 |
| --- | --- | --- |
| Controller | HTTPリクエストの受付、フォーム送信と入力チェックの処理、Service層との連携 | `UserController`、`PostController`、`ForgetPasswordController` |
| Service | 業務ロジックの実装、ControllerとDAOの仲介 | `UserService`、`PostService`、`RoleService` |
| DAO | データベース操作（登録・取得・更新・検索・削除） | `UserDao`、`PostDao`、`RoleDao` |
| Entity | JPA/Hibernateによるテーブルとリレーションのマッピング | `User`、`Post`、`Role` |

## セキュリティ

Spring Securityでリソースを保護し、ロールに基づいたアクセス制御を行っています。

| ロール | できること |
| --- | --- |
| Admin | ユーザーの登録・編集・削除、ユーザー情報の閲覧、投稿の閲覧 |
| User | ログイン、自分の投稿の作成・編集・削除、他のユーザーの投稿の閲覧、ユーザーと投稿の検索、パスワードの再設定 |

投稿の所有者は、ログイン中のユーザーのIDで確認しています。

### パスワードの保護

パスワードは平文では保存しません。ユーザー登録時とパスワード変更時に、`BCryptPasswordEncoder` で暗号化してからMySQLに保存します。

```text
平文パスワード -> BCryptPasswordEncoder -> BCryptハッシュ -> MySQL
```

### パスワード再設定

```text
パスワードを忘れた場合 -> メールアドレス入力 -> 再設定トークン生成 -> メール送信
   -> 再設定リンク -> 新しいパスワード入力 -> BCrypt暗号化 -> データベース更新
```

## Excel出力

Apache POIを使い、ユーザー一覧をExcelファイルとして出力できます。出力項目は、名前、メールアドレス、登録日です。

## 画像アップロード

ユーザーの登録・編集時にプロフィール画像をアップロードできます。画像は `src/main/webapp/resources/img/` に保存され、ユーザー一覧に表示されます。

## スクリーンショット

### ログイン

![Login](GitPhoto/Login.png)

### 管理者：ユーザー一覧

![Admin User List](GitPhoto/UserList.png)

### ユーザーのホーム画面

![User Home](GitPhoto/UserHomeView.png)

### 投稿の作成

![Create Post](GitPhoto/UserPostCreatView.png)

### 管理者：ユーザー登録

![Admin Create User](GitPhoto/AdminUserCreate.png)

### 管理者：他のユーザーの投稿を表示

![Admin Viewing Other User's Posts](GitPhoto/AdminViewingOtherPost.png)

### ユーザー検索

![Search User](GitPhoto/SearchUser.png)

### ユーザー一覧のExcel出力

![Export User List to Excel](GitPhoto/ExportingUserListExcel.png)

### パスワード再設定メール

![Password Reset Email](GitPhoto/PasswordResetLinkEmail.png)

### パスワード再設定

![Password Reset](GitPhoto/PasswordResetViaEmail.png)

## 環境構築

### 必要なもの

- Java 17
- Apache Maven
- Apache Tomcat
- MySQL 8.0

### 手順

1. リポジトリをクローンします。

   ```bash
   git clone https://github.com/htet-oo/spring-dao-blog.git
   ```

2. アプリケーション用のMySQLデータベースを作成します。
3. プロジェクトの設定ファイルで、データベースの接続情報（URL、ユーザー名、パスワード）を設定します。
4. パスワード再設定メールの送信に使うメール（SMTP）設定を行います。
5. Mavenでビルドし、Tomcatにデプロイします。

データベースやメールの実際の認証情報は、リポジトリにコミットしないでください。

## このプロジェクトで学んだこと

- Spring MVCとレイヤードアーキテクチャによるJava Webアプリケーションの開発
- Spring Securityによる認証・認可とロールベースのアクセス制御
- HibernateとMySQLを使ったCRUD処理と検索
- BCryptによるパスワード保護と、トークンを使ったメールでのパスワード再設定
- 入力チェック、ファイルアップロード、Apache POIによるExcel出力
- GitとGitHubによるバージョン管理

## 今後の改善点

- UI/UXの改善
- ユーザーと投稿のページネーション追加
- 投稿検索の改善
- エラーハンドリングの改善
- 自動テストの追加
- セキュリティ設定の強化
- 投稿のカテゴリとタグの追加
- ユーザープロフィール編集機能の追加

## 作成者

**HTET OO WAI YAN**

GitHub: [htet-oo](https://github.com/htet-oo)
