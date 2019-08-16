# テンプレートを使ってみよう

## Gosu / DXRuby / Nyle

定型の構造を持つようなプログラムを効率的に書くことができるように  
以下のいくつかのゲーム(グラフィック)ライブラリについてテンプレートが用意されています。  

- Gosu (ゲームライブラリ)
- DXRuby (ゲームライブラリ)
- Nyle (グラフィックライブラリ)

&nbsp; 

[テンプレート]メニューの中にある各項目を選ぶことによって、  
該当するテンプレートの内容がプログラム編集エリアに入力されます。  

図は DXRubyのテンプレートを選択した例で、新たなタブが追加されて  
そこにテンプレートの内容が反映されています。  

![](images/5_1_1.png)

![](images/5_1_2.png)

---

### 補足事項

- テンプレートの種類および内容をカスタマイズすることはできません。<br>(関連情報として [こちら](FAQ#rbpad%E3%81%AE%E4%BB%95%E6%A7%98%E3%81%AA%E3%81%A9) もご参照ください)  

- テンプレート機能は雛型となるプログラムファイルを読込むだけですので、<br>実際に Gosu, DXRuby, Nyleのプログラムとして実行させるには、<br>別途それぞれのライブラリのインストールが必要です。<br>(詳細については、各ライブラリに関するドキュメントをご参照ください)  

- 各ライブラリのテンプレートの内容は、下記のように記述されています。

##### [Gosu]

~~~ruby
require 'gosu'

class Screen < Gosu::Window
  def initialize
    super 640, 480, false
    self.caption = 'Gosu'
  end

  def draw
  end

  def update
    close if Gosu.button_down?(Gosu::KB_ESCAPE)
  end
end

screen = Screen.new
screen.show
~~~

##### [DXRuby]

~~~ruby
require 'dxruby'

Window.caption = 'DXRuby Application'
Window.width   = 640
Window.height  = 480
Window.bgcolor = C_BLACK
Window.x       = 260
Window.y       = 240

Window.loop do
  break if Input.key_release?(K_ESCAPE)
end
~~~

##### [DXRuby (クラス)]

~~~ruby
require 'dxruby'

class Screen
  def initialize
    Window.caption = 'DXRuby Application'
    Window.width   = 640
    Window.height  = 480
    Window.bgcolor = C_BLACK
    Window.x       = 260
    Window.y       = 240
  end

  def draw
    Window.loop do
      break if Input.key_release?(K_ESCAPE)
    end
  end
end

screen = Screen.new
screen.draw
~~~

##### [Nyle]

~~~ruby
require 'nyle'

screen = Nyle.create_screen(640, 480, {bgcolor: :BLACK})

def screen.setup
end

def screen.draw
end

def screen.update
  Nyle.quit if Nyle.key_release?(:ESCAPE)
end

screen.start
~~~

##### [Nyle (クラス)]

~~~ruby
require 'nyle'

class Screen < Nyle::Screen
  def initialize
    super(640, 480, {bgcolor: :BLACK})
  end

  def draw
  end

  def update
    Nyle.quit if Nyle.key_release?(:ESCAPE)
  end
end

screen = Screen.new
screen.show_all
Nyle.main
~~~

&nbsp; &nbsp;

