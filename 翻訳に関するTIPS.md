# Railsガイド Wiki

翻訳や仕組みに関する情報をまとめています。

## GTT(Google Translator Toolkit)の使い方

Railsチュートリアルの[Google Translator Toolkit (GTT) の使い方](https://www.facebook.com/notes/ruby-on-rails-tutorial-%E7%BF%BB%E8%A8%B3%E3%82%B0%E3%83%AB%E3%83%BC%E3%83%97/google-translator-toolkit-gtt-%E3%81%AE%E4%BD%BF%E3%81%84%E6%96%B9/170100333166820)を参照のこと。

## GTTで翻訳する際の注意点 (自動的にTMに登録されるのでその際の注意点)

### GTTにアップロードする前に、文中の改行タグを削除する

![GTT TIPS 000](https://dl.dropboxusercontent.com/u/2819285/gtt-tips_000.png)

文中に改行が入っていることで、完全一致するべき文章が完全一致しなくなり、差分翻訳が効率的に行えなくなるため。


### 短い文の訳では、なるべくコンテキストの依存した翻訳をしない

[![GTT Tips 001](https://dl.dropboxusercontent.com/u/2819285/gtt-tips_001.png)]((https://idobata.io/archives/messages/6626248)
)

## GTT上で空白スペースが圧縮されてしまう問題

> NOTE: 最近のGTTだと修正されてるかも...?

GTTにアップロードすると、コード部の空白が乱れてしまうことがありますが、 __空白スペースで適切に調整してもダウンロード時に圧縮されてしまいます__。

このため、Railsガイドでは特殊タグや全角スペース(半角スペース4つ分)を使って調整しています。

> 特殊タグの文法:
> /\[W(\d)\]/

従って、例えば、GTT上で空白スペースを調節する場合は次のように対処します。

- 半角空白スペース2つ分を入力したい => `[W2]`
- 半角空白スペース4つ分を入力したい => `　`(全角スペース) または `[W4]` # レイアウトが整うため全角スペース推奨
- 半角空白スペース6つ分を入力したい => `[W6]`

