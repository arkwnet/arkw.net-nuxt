<template>
  <div class="left">
    <div class="products">
      <h2>
        <span>Android</span>
        {{ $t("software.type.sub.utility") }}
      </h2>
      <div class="box">
        <Card
          href="https://play.google.com/store/apps/details?id=jp.arkw.swarmskytox"
          src="products/swarmskytox"
          title="SwarmskyToX"
          description="Swarmsky経由でMisskeyに投稿されたノートをX (旧Twitter) へ転送するアプリ"
        />
      </div>
      <br />
      <h2>
        <span>Windows 10/11</span>
        {{ $t("software.type.sub.game") }}
      </h2>
      <div class="box">
        <Card
          href="https://arkw.net/products/pc_game/hakotan/"
          src="products/hakotan"
          title="ハコ単 -箱入り英単語-"
          description="英単語を題材としたパズルゲーム。長い単語やコンボで高得点を目指せ!"
        />
        <Card
          href="https://arkw.net/products/pc_game/hiragana_erase/"
          src="products/hiragana_erase"
          title="ひらがないれーす"
          description="ひらがなを題材とした落ちものパズルゲーム"
        />
        <Card
          href="https://arkw.net/products/pc_game/qubefall/"
          src="products/qubefall"
          title="QubeFall"
          description="キューブを操り、敵を蹴散らす3Dアクションパズルゲーム"
        />
        <Card
          href="https://arkw.net/products/pc_game/more_subway_nagoya/"
          src="products/more_subway_nagoya"
          title="もっと! 地下鉄 大名古屋"
          description="Let's Go by Nagoya Municipal Subway! オープンソースの3DCG地下鉄運転ゲーム"
        />
        <Card
          href="https://arkw.net/products/pc_game/train_driver_entetsu/"
          src="products/train_driver_entetsu"
          title="Train Driver 遠州鉄道編"
          description="3DCGトレインシミュレータ。遠州鉄道2000系電車で新浜松～第一通りを運転できます"
        />
        <Card
          href="https://arkw.net/products/pc_game/train_chicken_race/"
          src="products/train_chicken_race"
          title="トレインチキンレース"
          description="電車でチキンレースをしてみませんか? 3Dシミュレーションゲーム"
        />
        <Card
          href="https://arkw.net/products/win/TypingFactory/"
          src="products/typing"
          title="タイピングファクトリー"
          description="英単語や地名など短い文を連続して入力するタイピングゲーム"
        />
        <Card
          href="https://arkw.net/products/pc_game/thsu/"
          src="products/thsu"
          title="東方静岡大 ～ National university with garbage affairs system."
          description="地方国立弾幕遊戯 (アーカイブサイト。ゲーム本体の配布予定はありません)"
        />
      </div>
      <br />
      <h2>
        <span>Windows 10/11</span>
        {{ $t("software.type.sub.internet") }}
      </h2>
      <div class="box">
        <Card
          href="https://arkw.net/products/win/dualverse/"
          src="products/dualverse"
          title="Dualverse"
          description="究極のSNS廃人向けウェブブラウザ、誕生。"
        />
        <Card
          href="https://arkw.net/products/win/sumikko_ai/"
          src="products/sumikko"
          title="すみっコAI"
          description="画面の隅に生成AIチャットボットを常駐できるソフトウェア"
        />
      </div>
      <br />
      <h2>
        <span>Windows 10/11</span>
        {{ $t("software.type.sub.clock") }}
      </h2>
      <div class="box">
        <Card
          href="https://arkw.net/products/win/LTTimer/"
          src="products/lt_timer"
          title="ライトニングトークタイマー"
          description="ライトニングトーク (LT) に特化したタイマーソフトウェア"
        />
        <Card
          href="https://arkw.net/products/win/wsm/"
          src="products/wsm"
          title="WinSmartWatch"
          description="スマートウォッチをモチーフとしたデスクトップアクセサリ"
        />
      </div>
      <br />
      <h2>
        <span>Windows 10/11</span>
        {{ $t("software.type.sub.utility") }}
      </h2>
      <div class="box">
        <Card
          href="https://arkw.net/products/win/cheaptunes2/"
          src="products/cheaptunes2"
          title="CheapTunes2"
          description="MicroSDカードを使用する安価なMP3プレーヤーをターゲットとした音楽管理ツール"
        />
        <Card
          href="https://arkw.net/products/win/cpr/"
          src="products/cpr"
          title="コピペレコーダー"
          description="クリップボードのコピー履歴を保持し、再利用できるソフトウェア"
        />
        <Card
          href="https://arkw.net/products/win/battery_navi/"
          src="products/batterynavi"
          title="バッテリーナビ"
          description="常に最前面でノートPCのバッテリー残量と使用可能時間を表示するソフトウェア"
        />
        <Card
          href="https://arkw.net/products/win/soupwarrior/"
          src="products/soupwarrior"
          title="SoupWarrior"
          description="複数のソースコードを1つのファイルへ結合するHSP3向けコーディング支援ツール"
        />
        <Card
          href="https://arkw.net/products/win/eims/"
          src="products/eims"
          title="はじめての写真管理S"
          description="視覚的かつシンプルに大量の写真を管理できるソフトウェア"
        />
      </div>
      <br />
      <h2>
        <span>Windows 10/11</span>
        {{ $t("software.type.sub.editor") }}
      </h2>
      <div class="box">
        <Card
          href="https://arkw.net/webgeki/wg/"
          src="products/webgeki"
          title="ウェブ撃"
          description="オープンソースの次世代型ウェブサイト制作ツール"
        />
        <Card
          href="https://arkw.net/products/win/TriEditorLE/"
          src="products/tried"
          title="TriEditor LE"
          description="学習用途に特化したHTML/CSS用のテキストエディタ"
        />
        <Card
          href="https://nagaharu.github.io/"
          src="products/nghr"
          title="Nagaharu"
          description="シンプルに使えるオープンソースの文書作成ソフトウェア"
        />
      </div>
      <br />
      <h2>
        <span>Windows 10/11</span>
        {{ $t("software.type.sub.eol") }}
      </h2>
      <p>
        <a href="https://arkw.net/products/win/eim2/">
          <img src="../assets/img/products/eim2.png" class="social" />
          はじめての写真管理2
        </a>
        <br />
        <a href="https://arkw.net/products/win/old/EImageManage_1.1.2.exe">
          <img src="../assets/img/products/download.png" class="social" />
          はじめての写真管理 Version 1.1.2 インストーラー版
        </a>
        <br />
        <a href="https://arkw.net/products/win/old/EImageManage_1.1.2.zip">
          <img src="../assets/img/products/folder-zipper.png" class="social" />
          はじめての写真管理 Version 1.1.2 ポータブル版
        </a>
        <br />
        <a href="https://arkw.net/products/win/old/EDigitalDiary_1.0.zip">
          <img src="../assets/img/products/folder-zipper.png" class="social" />
          はじめてのデジタル日記 Version 1.0
        </a>
        <br />
        <a href="https://arkw.net/products/win/old/EasyAddress_1.0.1.zip">
          <img src="../assets/img/products/folder-zipper.png" class="social" />
          かんたん住所録 Version 1.0.1 修正版
        </a>
        <br />
        <a href="https://arkw.net/products/win/old/e_page_editor_1.0.1.zip">
          <img src="../assets/img/products/folder-zipper.png" class="social" />
          E-Page Editor Version 1.0.1
        </a>
        <br />
        <a href="https://arkw.net/products/win/old/Okoshimon_1.0.1.zip">
          <img src="../assets/img/products/folder-zipper.png" class="social" />
          おこしもん Version 1.0.1
        </a>
        <br />
        <a href="https://arkw.net/products/win/old/SimpleShinchoku_1.0.zip">
          <img src="../assets/img/products/folder-zipper.png" class="social" />
          シンプル進捗管理 Version 1.0
        </a>
        <br />
        <a href="https://arkw.net/products/win/old/Jikagaki_1.0.1.zip">
          <img src="../assets/img/products/folder-zipper.png" class="social" />
          直書きランチャー Version 1.0.1
        </a>
        <br />
        <a href="https://arkw.net/products/win/old/ShiseiChecker_1.0.zip">
          <img src="../assets/img/products/folder-zipper.png" class="social" />
          姿勢チェッカー for Windows Version 1.0
        </a>
        <br />
      </p>
      <br />
      <h2>{{ $t("software.type.sub.webservice") }}</h2>
      <div class="box">
        <Card
          href="https://arkw.net/products/web/fontpolice/"
          src="products/fontpolice"
          title="フォント警察AI"
          description="AIがアップロード画像からフォント名を特定するウェブサービス"
        />
        <Card
          href="https://psk.arkw.net/"
          src="products/psk"
          title="プロ生進捗管理"
          description="その日に出した進捗を気軽に記録できるウェブサービス"
        />
      </div>
      <br />
      <h2>
        <span>{{ $t("software.type.main.webapp") }}</span>
        {{ $t("software.type.sub.game") }}
      </h2>
      <div class="box">
        <Card
          href="https://arkw.net/products/web/prohaya/"
          src="products/prohaya"
          title="プロ生早押しクイズ"
          description="プロ生ちゃんや情報処理研究会のキャラクターと早押しクイズで対決!"
        />
      </div>
      <br />
      <h2>
        <span>{{ $t("software.type.main.webapp") }}</span>
        {{ $t("software.type.sub.clock") }}
      </h2>
      <div class="box">
        <Card
          href="https://arkw.net/products/web/pronama_clock/"
          src="products/pronama_clock"
          title="プロ生時計"
          description="オープンソースのデジタル時計「Ahoxa」にプロ生テーマを収録!"
        />
        <Card
          href="https://arkw.net/products/web/ahoxa/"
          src="products/ahoxa"
          title="Ahoxa"
          description="全画面で時計を表示するオープンソースのウェブアプリ"
        />
      </div>
      <br />
      <h2>
        <span>{{ $t("software.type.main.webapp") }}</span>
        {{ $t("software.type.sub.utility") }}
      </h2>
      <div class="box">
        <Card
          href="https://arkw.net/products/web/venuenavui/"
          src="products/venuenavi"
          title="Venue Navi"
          description="地図の代わりに近隣スポット10箇所だけを文字で表示するウェブアプリ"
        />
        <Card
          href="https://arkw.net/products/web/mimerge/"
          src="products/mimerge"
          title="MiMerge"
          description="1～2つのMisskeyユーザのフォローやフォロワーを一覧比較できるウェブアプリ"
        />
        <Card
          href="https://arkw.net/products/web/atck/"
          src="products/atck"
          title="Article Checker"
          description="文章を検査し、「日本語の使い方」や「読みやすさ」をチェックするツール"
        />
      </div>
      <br />
      <h2>
        <span>{{ $t("software.type.main.webapp") }}</span>
        {{ $t("software.type.sub.generator") }}
      </h2>
      <div class="box">
        <Card
          href="https://arkw.net/products/web/btr/"
          src="products/btr"
          title="ぼざろ写真メーカー"
          description="写真に「ぼっち・ざ・ろっく！」のダム映像風テロップを入れるウェブアプリ"
        />
        <Card
          href="https://arkw.net/products/web/dokaben/"
          src="products/dokaben"
          title="ドカベンメーカー"
          description="「ドカベン」のロゴ風画像を作成できるウェブアプリ"
        />
        <Card
          href="https://arkw.net/products/web/shazai/"
          src="products/shazai"
          title="謝罪しろ! ジェネレータ"
          description="伊勢原名物「謝罪しろ!」看板がウェブブラウザで作り放題"
        />
        <Card
          href="https://arkw.net/products/web/dragon/"
          src="products/dragon"
          title="好きなジェネレータ発表ドラゴン"
          description="ボタン一発で作れるやつ"
        />
        <Card
          href="https://arkw.net/products/web/hakase/"
          src="products/hakase"
          title="教えて! ハカセ ジェネレータ"
          description="「教えて! ○○ハカセ」の画像を作成できるウェブアプリ"
        />
        <Card
          href="https://arkw.net/products/web/smsg/"
          src="products/smsg"
          title="支離滅裂な思考・発言 ジェネレータ"
          description="「支離滅裂な思考・発言」の画像を作成できるウェブアプリ"
        />
      </div>
      <br />
      <h2>
        <span>{{ $t("software.type.main.webapp") }}</span>
        {{ $t("software.type.sub.shaban") }}
      </h2>
      <div class="box">
        <Card
          href="https://arkw.net/products/web/kintetsu/"
          src="products/kintetsu"
          title="近鉄車番検索"
          description="近鉄車両の車両番号、両数、電算記号などを検索できるウェブアプリ"
        />
        <Card
          href="https://arkw.net/products/web/meitetsu/"
          src="products/meitetsu"
          title="名鉄車番検索"
          description="名鉄車両の車両番号、両数、電算記号などを検索できるウェブアプリ"
        />
      </div>
      <br />
      <h2>
        <span>{{ $t("software.type.main.webapp") }}</span>
        {{ $t("software.type.sub.other") }}
      </h2>
      <div class="box">
        <Card
          href="https://arkw.net/products/web/missdui/"
          src="products/missdui"
          title="密斯対 (MissDui)"
          description="将Misskey筆記転換為偽中国語的網絡応用程序"
        />
        <Card
          href="https://arkw.net/products/web/569/"
          src="products/569"
          title="語録チェッカー"
          description="一億総淫夢厨時代に必携。文中の語録を強調表示するウェブアプリ"
        />
        <Card
          href="https://arkw.net/products/web/ketsupin/"
          src="products/ketsupin"
          title="ケツピンカッター"
          description="ケツピン画像の両端をカットする反SDGsアプリ"
        />
        <Card
          href="https://arkw.net/products/web/mygen/"
          src="products/mygen"
          title="マイ元号メーカー"
          description="2019年エイプリルフール企画"
        />
      </div>
      <br />
      <h2>
        <span>{{ $t("software.type.main.webapp") }}</span>
        Arakawa Web Tools
      </h2>
      <p>
        <a href="https://arkw.net/products/web/tools/kutouten/">
          <img
            src="https://arkw.net/products/web/tools/icon_kutouten_16.png"
            class="social"
          />
          句読点変換
        </a>
        <br />
        <a href="https://arkw.net/products/web/tools/indent/">
          <img
            src="https://arkw.net/products/web/tools/icon_indent_16.png"
            class="social"
          />
          インデント変換
        </a>
        <br />
        <a href="https://arkw.net/products/web/tools/wordcount/">
          <img
            src="https://arkw.net/products/web/tools/icon_wordcount_16.png"
            class="social"
          />
          文字数カウント
        </a>
        <br />
        <a href="https://arkw.net/products/web/tools/dekamoji/">
          <img
            src="https://arkw.net/products/web/tools/icon_dekamoji_16.png"
            class="social"
          />
          デカ文字エディタ
        </a>
        <br />
        <a href="https://arkw.net/products/web/tools/imgsize/">
          <img
            src="https://arkw.net/products/web/tools/icon_imgsize_16.png"
            class="social"
          />
          画像サイズ表示
        </a>
        <br />
        <a href="https://arkw.net/products/web/tools/dummyimg/">
          <img
            src="https://arkw.net/products/web/tools/icon_dummyimg_16.png"
            class="social"
          />
          ダミー画像生成
        </a>
      </p>
      <br />
      <h2>
        <span>{{ $t("software.type.main.dev") }}</span>
        {{ $t("software.type.sub.js") }}
      </h2>
      <div class="box">
        <Card
          href="https://arkw.net/products/dev/AoiEngine/"
          src="products/aoi"
          title="AoiEngine"
          description="コンテンツ開発を効率化するJavaScriptゲームエンジン"
        />

        <Card
          href="https://arkw.net/products/dev/katamuki_js/"
          src="products/katamuki"
          title="Katamuki.js"
          description="ウェブページ上の文字を綺麗に表示できるJavaScriptライブラリ"
        />
        <Card
          href="https://arkw.net/products/dev/emotion_cover/"
          src="products/emotion_cover"
          title="Emotion Cover"
          description="HTML5 Canvas/JavaScript製のスライドショースクリプト"
        />
      </div>
      <br />
      <h2>
        <span>{{ $t("software.type.main.dev") }}</span>
        {{ $t("software.type.sub.css") }}
      </h2>
      <div class="box">
        <Card
          href="https://arkw.net/products/dev/arkw_tmpl/"
          src="products/atmpl"
          title="Arakawa Template"
          description="汎用的なウェブサイト用CSSテンプレート"
        />
        <Card
          href="https://github.com/arkwnet/AkariFramework"
          src="products/akari"
          title="AkariFramework"
          description="シンプルなCSSフレームワーク (Bijou CSS Framework ベース)"
        />
      </div>
      <br />
      <h2>
        <span>{{ $t("software.type.main.dev") }}</span>
        {{ $t("software.type.sub.cms") }}
      </h2>
      <div class="box">
        <Card
          href="https://github.com/arkwnet/SimplifiedCMS2"
          src="products/scms2"
          title="Simplified CMS 2"
          description="PHP製の簡易型CMS"
        />
        <Card
          href="https://github.com/arkwnet/SimplifiedCMS"
          src="products/scms"
          title="Simplified CMS"
          description="PHP製の超簡易型CMS"
        />
      </div>
      <br />
      <h2>M5Stack</h2>
      <div class="box">
        <Card
          href="https://www.hackster.io/arkw/pomodoro-eyes-f02a68"
          src="products/pomodoro_eyes"
          title="Pomodoro Eyes"
          description="美少女キャラクターが作業を見守ってくれるゲームを高度に抽象化したポモドーロタイマー"
        />
        <Card
          href="https://www.hackster.io/arkw/sake-meter-4801f7"
          src="products/sakemeter"
          title="酒メーター"
          description="体内アルコール量を簡単に入力・チェック。M5Stack Basicで適度な飲酒を目指しましょう!"
        />
        <Card
          href="https://protopedia.net/prototype/5755"
          src="products/cruconmate"
          title="CruConMate"
          description="クルーズコントロール非搭載車向けに、ペダルワークで定速走行機能を代用するM5StickCアプリケーション"
        />
        <Card
          href="https://github.com/arkwnet/M5StickClock"
          src="products/m5sc"
          title="M5StickClock"
          description="M5StickC専用のデジタル時計"
        />
      </div>
      <br />
      <h2>{{ $t("software.type.sub.doujin") }}</h2>
      <div class="box">
        <Card
          href="https://arkw.net/contents/slimdot/"
          src="products/slimdot"
          title="SlimDot"
          description="ソフトウェア開発や旅行など幅広い記事を収録した、自称・日本一「薄い」技術系同人誌"
        />
        <Card
          href="https://arkw.work/doujin/index.html"
          src="products/public_transport_hardoff"
          title="公共交通で巡る ハードオフ全店ガイド"
          description="ハードオフの日本国内全店舗を対象に、鉄道・路線バス・徒歩を組み合わせたアクセス経路など情報が満載の非公式本"
        />
        <Card
          href="https://arkw.work/doujin/index.html#enginner-cn"
          src="products/engineer_cn"
          title="エンジニアの中国語入門"
          description="技術資料のリーディングに特化した中国語入門書。コラムや中国旅行ガイドなどおまけコンテンツも満載!"
        />
        <Card
          href="https://arkw.work/doujin/index.html#iroiro-android"
          src="products/iroiro_android"
          title="イロイロ・アンドロイド!!"
          description="元々のハード/ソフトを破壊しない範囲で、スマホなどAndroidデバイスを限界まで活用していきます"
        />
        <Card
          href="https://arkw.work/doujin/index.html#abnormal-distribution"
          src="products/abnormal_distribution"
          title="異常頒布"
          description="キャッシュレス決済、POSレジ…一部の界隈で行われている異常な頒布をフルカラー写真付きで紹介"
        />
        <Card
          href="https://arkw.work/doujin/index.html#trainsim-cookbook"
          src="products/trainsim_cookbook"
          title="トレインシミュレータクックブック"
          description="3Dやサウンド処理などトレインシミュレータ開発に必須の知識をサンプルプログラムで分かりやすく解説"
        />
      </div>
    </div>
    <br />

    <!-- コンテンツ -->
    <h1 class="heading">{{ $t("heading.contents") }}</h1>
    <p>
      <a href="https://otajien.arkw.work/" target="blank">
        <nuxt-img src="/img/links/otajien.svg" width="180" />
      </a>
      <br />
      <a href="https://arkw.net/contents/odeyame2/">
        <nuxt-img src="/img/links/odeyame2.png" width="180" format="webp" />
      </a>
      <br />
      <a href="https://arkw.net/contents/odeyame/">
        <nuxt-img src="/img/links/odeyame.png" width="180" format="webp" />
      </a>
      <br />
      <a href="https://arkw.net/contents/ahiru/">
        <nuxt-img src="/img/links/ahiru.png" width="180" format="webp" />
      </a>
    </p>
    <p>
      <a href="https://arkw.work/doujin/">荒川の同人活動</a>
      <br />
      <a href="http://arkw.client.jp">Arakawa No-SSL</a>
      <br />
      <a href="https://arkw.net/blog/">Arakawa Blog</a>
      <br />
      <a href="https://arkw.net/old/" target="blank">旧トップページ</a>
      <br />
      <a href="https://arkw.net/contents/bg_archive/">背景画像アーカイブ</a>
      <br />
      <a href="https://arkw.net/contents/axella/">Team Axella 跡地</a>
      <br />
    </p>
    <p>
      <a
        href="https://steamcommunity.com/id/arkw0/myworkshopfiles/?appid=573090"
        target="blank"
      >
        Stormworks ワークショップ
      </a>
      <br />
      -
      <a
        href="https://steamcommunity.com/sharedfiles/filedetails/?id=2978083532"
        target="blank"
      >
        DLB1ディーゼル機関車
      </a>
    </p>
    <br />

    <!-- リンク集 -->
    <h1 class="heading">{{ $t("heading.links") }}</h1>
    <p>
      <a href="http://yotiosoft.com/" target="blank">
        <nuxt-img src="/img/links/yotiosoft.svg" width="180" />
      </a>
      <br />
      <a href="https://nonasaba.net/" target="blank">
        <nuxt-img src="/img/links/nonasaba.png" width="180" format="webp" />
      </a>
      <br />
      <a href="https://yude.jp/" target="blank">
        <nuxt-img src="/img/links/yude.png" width="180" format="webp" />
      </a>
      <br />
      <a href="https://pepepper.net/" target="blank">
        <nuxt-img src="/img/links/pepepper.png" width="180" format="webp" />
      </a>
      <br />
      <a href="http://bvetk.arkw.net/" target="blank">
        <nuxt-img src="/img/links/bvetk.png" width="180" format="webp" />
      </a>
      <br />
      <a href="https://gakujochan.com/" target="blank">
        <nuxt-img src="/img/links/gakujo.png" width="180" format="webp" />
      </a>
      <br />
      <a href="https://hishoutai.arkw.net/" target="blank">
        <nuxt-img src="/img/links/hishoutai.png" width="180" format="webp" />
      </a>
      <br />
      <a href="https://zopfco.de/" target="blank">Zopfcode</a>
      <br />
      <a href="https://ameblo.jp/hiderukario/" target="blank">
        ポケ工房 (PocketFactory) / 山本技研
      </a>
    </p>
    <br />
    <p>
      <a href="https://www.shizuoka.ac.jp/" target="blank">
        <nuxt-img
          src="/img/links/shizuoka.gif"
          width="180"
          class="link-banner"
        />
      </a>
      <br />
      <a href="https://sites.google.com/view/happy-busy/" target="blank">
        <nuxt-img src="/img/links/happybusy.png" width="180" format="webp" />
      </a>
      <br />
      <a href="http://hsp.tv/" target="blank">
        <nuxt-img src="/img/links/hsptv_bnr.gif" format="webp" />
      </a>
      <br />
      <a href="https://pass-case.com/" target="blank">Pass-case</a>
      <br />
      <a href="http://shinohara03.starfree.jp/" target="blank">
        Optinum Surviter
      </a>
      <br />
      <a href="https://uotaka.hamazo.tv/" target="blank">うおたか奮闘記</a>
      <br />
      <a href="http://ramlife.net/" target="blank">ラム・ライフ</a>
      <br />
      <a href="https://www.wizforest.com/" target="blank">魔法使いの森</a>
      <br />
      <a href="http://kusoft.moo.jp/" target="blank">KUsoft</a>
      <br />
      <a href="https://satoyama-nogyo.com/" target="blank">
        里山農業プロジェクト
      </a>
    </p>
    <br />
    <p>
      <nuxt-img src="/img/links/banner.png" />
      <br />
      当ウェブサイトはリンクフリーです。
      <br />
      バナーが必要な方は、こちらの画像をご利用ください。
    </p>
  </div>
</template>

<script setup>
import Card from "./Card.vue"
</script>
