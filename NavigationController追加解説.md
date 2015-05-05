## 2.1 UINavigationController の追加解説

#### 最初の演習が，テキスト通り素直に実装するとおそらくできない...

単純にテキストがすごくわかりにくいだけですね．とりあえず解決方法から順に説明します．

**多分起こる間違い：StoryboardにはじめからあるViewControllerのクラスをMixiViewControllerに指定してしまう！**

### 解決方法

##### StoryBoardにはじめからあるViewControllerとは別に，"MixiViewController"をつくる！

たぶん，テキスト通りに進めると，はじめから置いてあるやつを"MixiViewController"ってしたくなると思うんですけど，そうじゃないっす！

状況としては，

- ViewControllerが2つあって
- 1つのクラスはViewController
- もう1つは，クラスもStoryboardIDも MixiViewController (任意)
- 起動時の画面は ViewController の方(→が乗っかってる)

![Storyboard](wiki/images/storyboard.png)

**これで解決！**

### どうなっているのか
大まかに何をしているのかというと，

- NavigationControllerをつくってMixiViewControllerクラスのオブジェクトである"viewController"を表示
- "viewController"のボタンが押されたら，また新しく画面を作って遷移する

##### 1 起動したらViewControllerを立ち上げて，NavigationControllerを生成する


```objective-c
// ViewContorller.m

- (void)viewDidAppear:(BOOL)animated
 {
     [super viewDidAppear:animated];
     // 1:MixiViewControllerのオブジェクトを生成
     UIViewController *viewController = [self.storyboard instantiateViewControllerWithIdentifier:@"MixiViewController"];

     // 2:1で作ったviewControllerをルートに持つUINavigationControllerのオブジェクトを生成
     UINavigationController *navigationController = [[UINavigationController alloc] initWithRootViewController:viewController];

     // 3:2でつくったnavigationControllerを表示
     [self presentViewController:navigationController animated:YES completion:nil];
     
 }
```

**このとき，Viewに表示されているのはMixiViewControllerの方です！**  
つまり，こいつが呼ばれるのは最初の1回だけ！  
ViewDidLoadにNSLog書いてなんか吐かせればわかるかと

##### 2 MixiViewControllerの方では，ボタンが押されたら新しくオブジェクトつくって遷移させる


```objective-c
// MixiVewController.m

- (IBAction)pushButtonTapped:(id)sender
{
    // MixiViewControllerクラスのオブジェクト生成
    MixiViewController *viewController = [self.storyboard instantiateViewControllerWithIdentifier:@"MixiViewController"];
    
    // 上で作った画面に遷移！
    [self.navigationController pushViewController:viewController animated:YES];
}

```

#### 要は？
要は，ViewControllerが呼ばれないとNavigationControllerが生成されない！＝ 遷移できない！