## アクセシビリティ

基本的には最低限のアクセシビリティに準拠すること。  
概要については下記サイトを参照のこと。

本ガイドラインではタブ操作、スクリーンリーダーに対応したマークアップを心がけることを目的としています。

W3C 公式サイト  
https://momdo.github.io/wai-aria-1.1/

Google developers  
https://developers.google.com/web/fundamentals/accessibility?hl=ja


### スクリーンリーダーのみで読ませたい文字を指定する

スクリーンリーダーのみで読ませたい文字を指定する場合はBootstrap4のScreen readersを使用します。

Bootstrap4 Screen readers
https://getbootstrap.com/docs/4.4/utilities/screen-readers/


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

下記のように.sr-only.sr-only-focusableクラスを付与することでスクリーンリーダーでのみ読まれます。

```
<span class="sr-only sr-only-focusable">メニューを開閉する</span>
```


### スクリーンリーダーで読ませたくない文字を指定する

スクリーンリーダーで読ませたくない文字を指定するにはaria-hidden="true"属性を付与します。

```
aria-hidden="true"
```

疑似要素等にアイコン等を指定する場合はspeak:none;スタイルを指定します。

```
.example::before{
    content:"x";
    speak: none;
}
```

例えばタブレット以下で非表示にする要素には以下のようにし、逆に表示する要素にはspeak: normal;を付与する
```
@media(max-width:991px){
    .example::before{
        content:"x";
        speak: none;
    }
}
@media(max-width:991px){
    .example{
        speak: normal;
    }
}
```

### ドロップダウンメニュー

href属性が空のリンク要素やリクリッカブルでない要素にボタンの意味合いをもたせるにはrole="button"を指定します。  
開閉メニューが存在することを示す、aria-haspopup="true"と開閉状態を示すaria-expanded="false"を指定します。  
開閉メニューにはトリガー要素のIDをaria-labelledby="[trigger_id]"で指定します。  
※JSでの制御はdata-toggle="[開閉メニューID]"で指定します。

```
<a href="" class="l-dropdown__trigger l-gnav__link" role="button" id="l-dropdown__trigger-1" data-toggle="l-dropdown-1" aria-haspopup="true" aria-expanded="false"><span>Nav</span></a>
<div id="l-dropdown-1" class="l-dropdown" aria-labelledby="l-dropdown__trigger-1">
    <div class="l-dropdown__wrapper">
        <ul class="l-dropdown__nav">
            <li class="l-dropdown__item"><a href="#" class="l-dropdown__link">DDnav01</a></li>
            …
        </ul>
    </div>
</div>
```