# インストール方法

下記の要領で rbpadをインストールしてください。  

~~~
gem install rbpad
~~~

依存パッケージの Ruby/GTK3, Ruby/GtkSourceView3 なども一緒にインストールされます。  
(動作環境の詳細は [こちら](Home#%E5%8B%95%E4%BD%9C%E7%92%B0%E5%A2%83) をご参照ください)  

&nbsp; &nbsp; 

## Windows
Ruby/GTK3などのネイティブライブラリをコンパイルするため、Devkitの導入が必要です。  

Rubyをインストールする際に、[https://rubyinstaller.org/downloads/](https://rubyinstaller.org/downloads/)で提供されている  
Devkitを含んだ形態のインストーラを使用することをお勧めします。

## macOS
Ruby/GTK3などのネイティブライブラリの導入が必要です。  

パッケージマネージャとして Homebrewをお使いの場合、  
rbpadのインストール前に下記のコマンドを実行しておいてください。

~~~
brew install cairo
brew install glib2
brew install gobject-introspection
brew install atk
brew install pango
brew install gtk\+3
brew install gtksourceview3
~~~

&nbsp;

