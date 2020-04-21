# アクセシビリティ

基本的には最低限のアクセシビリティに準拠すること。
概要については下記サイトを参照のこと。

本ガイドラインではタブでの操作、スクリーンリーダーに対応したマークアップを心がけることを目的としています。

W3C 公式サイト
https://momdo.github.io/wai-aria-1.1/
Google developers
https://developers.google.com/web/fundamentals/accessibility?hl=ja


### 1.スクリーンリーダーのみでで読ませたい文字を指定する


```
.sr-only.sr-only-focusable
```
```
.sr-only{
    border: 0;
    clip: rect(0, 0, 0, 0);
    height: 1px;
    margin: -1px;
    overflow: hidden;
    padding: 0;
    position: absolute;
    width: 1px;
}
.sr-only-focusable:active, .sr-only-focusable:focus {
    clip: auto;
    height: auto;
    margin: 0;
    overflow: visible;
    position: static;
    width: auto;
}
```
