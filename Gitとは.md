# まずお勧めするリンク
* [【Git】オレならこう説明する！Git初心者への用語説明](https://qiita.com/nnahito/items/e546b27f73e7be131d4e)  
* [SubversionユーザがGitを使った時に勘違いした5つのこと](https://qiita.com/pink/items/30b3ca57ad6f6ac3979b)  

# リポジトリをただのクラウドとして使いたい時
Codeタブを開いて、
* add file -> upload file でアップロード
* Code -> Download ZIP でダウンロード

# gitらしくリポジトリを使いたい時
1. gitをインストール(詳細はググって)
1. Git Bashを開いてログイン(詳細はググって)
1. MonoDzukuro用のフォルダを作成
1. MonoDzukuro用フォルダで右クリックしてGit Bashを開く
1. git clone https://github.com/MonoDzukuro/benkyokai と入力
1. .gitフォルダと同じ階層で、ファイルを追加、または編集する
1. git add <ファイル名>と入力
1. git commit <ファイル名> 'コミットメッセージ'と入力
1. git push origin main:main と入力
1. 必要に応じて5~9を繰り返す

# 注意点
master、というキーワードがGitにはありましたが、つい先々月に、mainに変わったそうです。  
([GitHub、これから作成するリポジトリのデフォルトブランチ名が「main」に。「master」から「main」へ変更](https://www.publickey1.jp/blog/20/githubmainmastermain.html))  
なので、過去の記事でmasterと書いてある部分は、mainに置き換えると多分上手く行きます。

## GitHubの構造
皆さんはMonoDzukuroというOrganizationのMemberです。Owner権限が付与されています。  
勉強会については、Monodzukuroが持つbenkyokaiというrepositoryで行います。