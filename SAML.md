
ざっくり概念


![](https://user-images.githubusercontent.com/1722009/86742946-754d6580-c073-11ea-91d2-5982c6545193.png)
出典： https://www.cybernet.co.jp/onelogin/function/saml.html の画像より


## ポイント
1. 従来のシングルサインオンは「クッキー」前提のため自社サービス内に留まっていた
1. google/AWS/salesforceなどクラウドサービス対応のための仕組み


TrailHead内でSAML検索して関係するモジュールの下記について  
[Salesforce Identityの概要](https://trailhead.salesforce.com/ja/content/learn/modules/identity_basics/identity_basics_product)  
これは、SalesForce側にIdP（認証処理を行うところ）を設定しているように見える  
外部サイト側をIdPにしている例は下記を参照  
[Azure AD と Salesforce を SAML 連携し IdP-Initiated のシングル サインオン構成を一から構築する。](https://qiita.com/Shinya-Yamaguchi/items/cb866bfe36c775ce76a7)  

TrailHead内

[ID に関する用語](https://trailhead.salesforce.com/ja/content/learn/modules/identity_basics/identity_basics_protocols)
図は、urlのjaをenにしたら表示される（Saml XML)

[シングルサインオン用の SAML 設定](https://help.salesforce.com/articleView?id=sso_saml.htm&type=5)

# MyDomainの設定が必要

https://trailhead.salesforce.com/ja/content/learn/modules/identity_login/identity_login_my_domain  
> [私のドメイン] サブドメインを設けるのは、利便性や組織のログイン操作のブランド設定だけを目的としているのではありません。  
> ログインプロセスを細かく制御して、認証を簡素化することも目的としています。  
> 実際 Salesforce では、次の場合に [私のドメイン] サブドメインを設定する必要があります。  
>  同じブラウザを使用して複数の Salesforce で作業する  
>  外部 ID ベンダを使用したシングルサインオン (SSO) を設定する  
>  ユーザがソーシャルアカウントのログイン情報を使用して Salesforce 組織にログインできるように、認証プロバイダ (Google や Facebook など) を設定する  
>  Lightning コンポーネントタブ、Lightning ページ、Lightning アプリケーションビルダー、スタンドアロンアプリケーションで Lightning コンポーネントを使用する  

memo: MyDomainはTrailHead PlayGroundでは実施できない  
[[私のドメイン] を使用したログインプロセスのカスタマイズ](https://trailhead.salesforce.com/ja/content/learn/modules/identity_login/identity_login_my_domain)


# SSOの設定
[内部ユーザのシングルサインオンの設定](https://trailhead.salesforce.com/ja/content/learn/modules/identity_login/identity_login_sso)  
> このモジュールを完了すると、次のことができるようになります。  
> 統合 ID を作成する。  
> 外部 ID プロバイダからのシングルサインオンを設定する。  
> SAML 要求のトラブルシューティングに使用するツールを認識する。  

※ **統合IDを使用しなければいけないか？** -> SSO設定画面で変更可能

![設定画面](https://user-images.githubusercontent.com/1722009/86997458-127dda80-c1e9-11ea-8793-c20a998a1c33.png)