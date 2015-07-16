== 概要 ==
SemanticMapsは、SemanticMediaWiki上で地図を介してデータを扱うためのMediaWikiの拡張です。<br>
インストールすると、場所を地図上に表示できるようになります。<br>
また、地図を介して座標を入力できるようになります。

== インストール前の準備 ==
下記のインストール状況を確認し、必要に応じてインストールします。
*SemanticMediaWiki
*SemanticForms

== インストール方法 ==
SemanticMapsのインストールは、次の順序で行います。
<ol>
<li>SemanticMapsのダウンロード</li>
MediaWikiのExtensionであるSemanticMapsを「[http://mapping.referata.com/wiki/Semantic_Maps#Download ここ]」からダウンロードします。
<li>解凍とコピー</li>
ダウンロードしたファイルを "[wikipath]/extensions/" に解凍します。（Maps、SemanticMaps、Validatorの3つのフォルダができます）
<li>APIキーの取得</li>
利用する地図APIキーを取得します。[http://code.google.com/intl/ja/apis/maps/signup.html Google]と[https://developer.yahoo.com/wsregapp/ Yahoo!]を利用できます。
<li>SemanticMapsの有効化</li>
SemanticMapsを有効化するため、"[wikipath]/LocalSettings.php"を開いて、次の内容を追記します。
<pre>
# For Validator
require_once( "$IP/extensions/Validator/Validator.php" );

# For Maps
require_once( "$IP/extensions/Maps/Maps.php" );
# API keys configuration
$egGoogleMapsKey = ""; # GoogleMapsのAPIキー。
$egYahooMapsKey = ""; # YahooMapsのAPIキー。

# For SemanticMaps
require_once( "$IP/extensions/SemanticMaps/SemanticMaps.php" );
</pre>
</ol>

== 使用方法 ==

== 関連リンク ==

*[http://www.mediawiki.org/wiki/Extension:Semantic_Maps SemanticMaps本家]
*[http://mapping.referata.com/wiki/Semantic_Maps Referata]
