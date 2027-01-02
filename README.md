# Mashiko_himawari_3

<html lang="ja">
 <head>
  <meta charset="utf-8" />
  <meta name="viewport" content="width=device-width, initial-scale=1.0"> 

<style type="text/css">

  p {
color: #fffafa;
font-size: 1.5em;
 }
<!--
 .red {color:#ff0000;}
 .grey {color:#999999;}
 .snow {color:#fffafa;}
 .yellow {color:#ff0000; background:#ffff00;}
 .blue {color:#0000ff;}
 .white {color:#ffffff; blinking;}
 .waku {border:2px dotted #99cc66;
　　　　　　line-height: 200%;
　　　　　　padding: 10px;}
 -->
	
 #preview{
	position: relative;
	border: 3px solid #333;
	background: #444;
	padding: 5px;
	display: none;
	color: #FFF;
	text-align: center;
}

@media	screen and (min-width: 540px),
	screen and (orientation: landscape) {
   p.note { display: none; }
}

#wrap {background:none} /*PC用の背景はオフ*/
body::before {
  content:"";
  display:block;
  position:fixed;
  top:0;
  left:0;
  z-index:-1;
  width:100%;
  height:100vh;
  background:url(https://torokoid.github.io/Mashiko_himawari_3/20230812_017.JPG) center/cover no-repeat; /*fixedをトル！*/
  -webkit-background-size:cover;/*Android4*/
  }


    <title>いいねボタン</title>

        .like-container {
            display: flex;
            flex-direction: column;
            align-items: flex-start;
            gap: 10px; /* ボタン間のスペース */
        }

        .like-item {
            display: flex;
            align-items: center;
        }

        .like-button {
            padding: 5px 10px;
            background-color: #007bff;
            color: white;
            border: none;
            border-radius: 5px;
            cursor: pointer;
        }

        .like-button:hover {
            background-color: #0056b3;
        }

        .like-count {
            margin-left: 10px;
        }

</style>

<link href="https://cdnjs.cloudflare.com/ajax/libs/lightbox2/2.7.1/css/lightbox.css" rel="stylesheet">
 
</head>
<body>

<p class="note">
  モバイル端末をお使いの場合は、画面を横向きにすると
  より見やすくご覧頂けます。
</p>

<div style="background-color:rgb(255,255,255,0.5);">
<p class="topicpath"><a href="https://torokoid.github.io/mashiko_himawari/">2018年、2019年</a>><a href="https://torokoid.github.io/mashiko_himawari_2/">2021年</a>>2023年<br>><a href="https://torokoid.github.io/2024Jan_Thailand__7/">タイ植物園リンク</a><br>><a href="https://torokoid.github.io/2024_Sakura/" target="_blank">2024城址公園桜リンク</a><br>><a href="https://torokoid.github.io/2024_hitachi_kaihin/" target="_blank">2024/4/20ひたち海浜公園</a><br>><a href="https://torokoid.github.io/2024Apr_Maronie/" target="_blank">2024/4/27マロニエプラザ絵画展</a><br>><a href="https://torokoid.github.io/hagurosan/" target="_blank">ちょい古&マニアック、羽黒山から無線した記録</a><br>><a href="https://torokoid.github.io/mt_fuji/" target="_blank">2023年12月の富士山</a><br>><a href="https://torokoid.github.io/hagurosan2/" target="_blank">2022年4月、羽黒山のツツジ</a><br>><a href="https://torokoid.github.io/2024May_tanboref/" target="_blank">2024年5月、年に一度の田植え時期に見える、田んぼリフレクション</a><br>><a href="https://torokoid.github.io/kodomonomori/" target="_blank">宇都宮郊外の意外な穴場スポット「こどものもり公園」</a><br>><a href="https://torokoid.github.io/park-s-flower/" target="_blank">宇都宮市内、公園のお花が満開</a><br>><a href="https://twitter.com/sajyan" target="_blank">Xアカウントリンク、ほぼ毎日更新中</a><br>><a href="https://torokoid.github.io/2024May25_kenmin/" target="_blank">県民の森にバイクでお出かけ</a>><a href="https://torokoid.github.io/2024May_Kenmin_forest/" target="_blank">実は前の週にも県民の森</a><br>><a href="https://torokoid.github.io/20240526_HF_ant/" target="_blank">超マニアック、アマチュア無線のアンテナの話</a><br>><a href="https://torokoid.github.io/20240622_flower/" target="_blank">梅雨入り直前のお花たちを集めました</a><br>><a href="https://torokoid.github.io/20240630_flower/" target="_blank">梅雨時のしっとりしたお花たちです</a><br>><a href="https://torokoid.github.io/2023_thailand/" target="_blank">2023年、タイの日常風景</a><br>><a href="https://torokoid.github.io/2024Jul_tatekae/" target="_blank">2024年7月、お隣の家が建て替えで取り壊し</a><br>><a href="https://torokoid.github.io/2024_paris11/" target="_blank">2024年8月、高校の同級生（Bruce君）が訪れたフランスの写真集</a><br>><a href="https://torokoid.github.io/Mashiko_himawari_4/" target="_blank">2024年8月10日、益子ひまわり祭り写真集</a><br>><a href="https://torokoid.github.io/20240817_hagurosan/" target="_blank">2024年8月17日、羽黒山にお詣りと関東平野一望</a><br>><a href="https://torokoid.github.io/2023_thailand/" target="_blank">2024年8月31日、42年間勤めたHondaを無事退職</a><br>><a href="https://torokoid.github.io/after_911/" target="_blank">NHK9.11特集番組より、2001年9月11日アメリカ同時多発テロの直後に起こった出来事</a><br>><a href="https://torokoid.github.io/2024Aug_tatekae3/" target="_blank">2024年8月23日、お隣の敷地が地鎮祭〜新築工事</a><br>><a href="https://torokoid.github.io/20240930_hagurosan/" target="_blank">2024年9月30日、彼岸花の季節に羽黒山</a><br>><a href="https://torokoid.github.io/20241003_cluster/" target="_blank">2024年10月3日、メタバース空間のcluster主催者からCluster Acceleratorに推薦されたとの連絡！</a><br>><a href="https://torokoid.github.io/20241004_fukuwauchi/" target="_blank">2024年10月4日、定年退職１ヶ月後に旧職場のメンバーが飲み会を開催してくれました！</a><br>><a href="https://torokoid.github.io/2024Oct14_cosmos/" target="_blank">2024年10月14日、鬼怒川グリーンパークのコスモスが綺麗！</a><br>><a href="https://torokoid.github.io/2024Oct23_85Kenyuukai/" target="_blank">2024年10月23日、銀座散策と品川から屋形船あそび！</a><br>><a href="https://torokoid.github.io/20241103_Ibaraki_bike/" target="_blank">2024年11月3日、バイクツーリング、背景画像の３台目は女性ライダー！</a><br>><a href="https://torokoid.github.io/20241116_ClusteMBG-6-/" target="_blank">2024年11月16日、メタバース内で開催された音楽イベント。マイティヤさんの曲はTVで放送できるレベル！</a><br>><a href="https://torokoid.github.io/20241118_hagurosan/" target="_blank">2024年11月18日、20日のタイ旅行に先立ち、羽黒山神社で安全祈願！</a></p></div>


<h2><span class="yellow"><a href="https://torokoid.github.io/20241120-20250311_Thailand/" target="_blank">2024年11月20日~2025年3月11日、タイ旅行のリンクは別ページにまとめました。文字のクリックで一覧に飛びます(2025_03_15)</a></span></h2>

<h2><span class="yellow"><a href="https://torokoid.github.io/20250316_20250728_Tochigi/" target="_blank">2025年3月16日~2025年7月28日、日本滞在中の記録は別ページにまとめました。文字のクリックで一覧に飛びます(2025_08_03)</a></span></h2>

<h2><span class="yellow"><a href="https://torokoid.github.io/20250729_20260303_Thailand/" target="_blank">2025年7月29日~2026年3月3日、タイ滞在中の記録は別ページにまとめました。文字のクリックで一覧に飛びます(2026_03_23)</a></span></h2>

<h2><span class="yellow"><a href="https://torokoid.github.io/20260308_20260821_utsunomiya/" target="_blank">2026年3月8日~2026年8月21日、宇都宮周辺の記録は別ページにまとめました。文字のクリックで一覧に飛びます(2026_08_22)</a></span></h2>

<h2><span class="yellow"><a href="https://torokoid.github.io/20260822_20261125_utsunomiya_chiangrai/" target="_blank">2026年8月22日~2026年11月25日、宇都宮からタイ、チェンライまでの記録は別ページにまとめました。文字のクリックで一覧に飛びます(2026_11_25)</a></span></h2>


<div style="background-color:rgb(255,255,255,0.5);">
<p class="topicpath">


><a href="https://torokoid.github.io/20261126_chiangrai/" target="_blank">2026年11月26日 、霧の朝から、綺麗な西の空と市場でお買い物まで</a><br>><a href="https://torokoid.github.io/20261127_chiangrai/" target="_blank">2026年11月27日 、スコールで明けた朝から、王立大学の街と大学公営プールまで</a><br>><a href="https://torokoid.github.io/20261128_chiangrai/" target="_blank">2026年11月28日 、知り合い宅でお昼ご飯から、スーパーのサンタさん、夕焼けと星空まで</a><br>><a href="https://torokoid.github.io/20261129_chiangrai/" target="_blank">2026年11月29日 、お空のお月様から、いつもの大学プール、夕焼けと晩御飯まで</a><br>><a href="https://torokoid.github.io/20261130_chiangrai/" target="_blank">2026年11月30日 、朝のお月様から、鳥の餌やり、市場と星空まで</a><br>><a href="https://torokoid.github.io/20261201_chiangrai/" target="_blank">2026年12月01日 、東の空の日の出から、ご近所の新築祝いと西の空の夕焼けまで</a><br>><a href="https://torokoid.github.io/20261202_chiangrai/" target="_blank">2026年12月02日 、東の空の朝日から、PCに夢中なタイの5歳と西の空の夕焼けまで</a><br>><a href="https://torokoid.github.io/20261203_chiangrai/" target="_blank">2026年12月03日 、木々に差し込む朝日から、王立大学プールと水曜市場から夕焼けまで</a><br>><a href="https://torokoid.github.io/20261204_chiangrai/" target="_blank">2026年12月04日 、朝の竹ご飯と朝日から、チェンライ空港とショッピングモールまで</a><br>><a href="https://torokoid.github.io/20261205_chiangrai/" target="_blank">2026年12月05日 、東の空の朝日から、チェンライ市内を散策して西の空の夕陽まで</a><br>><a href="https://torokoid.github.io/20261206_chiangrai/" target="_blank">2026年12月06日 、朝日から、庭のお花と王立大学プールと夕陽まで</a><br>><a href="https://torokoid.github.io/20261207_chiangrai/" target="_blank">2026年12月07日 、いつもの朝日から、日曜開催の市場を巡って、夕陽と星空まで</a><br>><a href="https://torokoid.github.io/20261208_chiangrai/" target="_blank">2026年12月08日 、いつもの朝日から、チェンライ市街を散策、プールから星空まで</a><br>><a href="https://torokoid.github.io/20261209_chiangrai/" target="_blank">2026年12月09日 、朝日と夕暮れの定点観測に、火曜開催の市場と、郊外の温泉まで</a><br>><a href="https://torokoid.github.io/20261210_chiangrai/" target="_blank">2026年12月10日 、朝日とワンコから、熱帯の市場と夕暮れから星空まで</a><br>><a href="https://torokoid.github.io/20261211_chiangrai/" target="_blank">2026年12月11日 、朝日からプール、夕暮れから星空まで</a><br>><a href="https://torokoid.github.io/20261212_chiangrai/" target="_blank">2026年12月12日 、霧の朝から小学校の運動会、お花達と夕暮れのお月様と星空まで</a><br>><a href="https://torokoid.github.io/20261213_chiangrai/" target="_blank">2026年12月13日 、霧の後の朝陽から、プールの水泳教室、夕暮れのお月様と星空まで</a><br>><a href="https://torokoid.github.io/20261214_chiangrai/" target="_blank">2026年12月14日 、いつもの朝陽から、庭のお花と夕暮れのお月様と星空まで</a><br>><a href="https://torokoid.github.io/20261215_chiangrai/" target="_blank">2026年12月15日 、いつもの朝陽から、ご近所のお花とメンテで入れないプールからお月様と星空まで</a><br>><a href="https://torokoid.github.io/20261216_chiangrai/" target="_blank">2026年12月16日 、いつもの朝陽から、小学校の運動会と夕暮れさんピラーからお月様と星空まで</a><br>><a href="https://torokoid.github.io/20261217_chiangrai/" target="_blank">2026年12月17日 、6日目に突入した小学校の運動会と人気の食堂から、庭に土砂搬入と市場、雑貨屋、スーパーまで</a><br>><a href="https://torokoid.github.io/20261218_chiangrai/" target="_blank">2026年12月18日 、いつも朝陽と小学校セレモニー7日目最終日の様子から、いつものプールと、スーパーのマッサージ機、夕暮れの空まで</a><br>><a href="https://torokoid.github.io/20261219_chiangrai/" target="_blank">2026年12月19日 、いつも朝陽と人気に食堂から、市場を経由して、夕暮れの空と星空まで</a><br>><a href="https://torokoid.github.io/20261220_chiangrai/" target="_blank">2026年12月20日 、いつも朝陽と庭のお花達から、プールの休業と街のスーパーと夕暮れの空まで</a><br>><a href="https://torokoid.github.io/20261221_chiangrai/" target="_blank">2026年12月21日 、曇りの朝と庭のお花達から、日曜開催の市場とスーパーまで</a><br>><a href="https://torokoid.github.io/20261222_chiangrai/" target="_blank">2026年12月22日 、朝からの土砂降りと午後の曇り空、スーパーから庭のワンコと晩御飯まで</a><br>><a href="https://torokoid.github.io/20261223_chiangrai/" target="_blank">2026年12月23日 、曇り空の朝から、街の食堂と雑貨屋さんの造花、夕暮れ空とお月様まで</a><br>><a href="https://torokoid.github.io/20261224_chiangrai/" target="_blank">2026年12月24日 、曇りの朝から、ご近所の散策と畑の光景、プールと市場と夕暮れ空からお月様まで</a><br>><a href="https://torokoid.github.io/20261225_chiangrai/" target="_blank">2026年12月25日 、曇りの朝から、ワンコと庭のお花、市内のお店散策して夕暮れ空から満月まで</a><br>><a href="https://torokoid.github.io/20261226_chiangrai/" target="_blank">2026年12月26日 、濃霧の朝から、街を散策、夕焼けの中を移動して夕暮れから星空まで</a><br>><a href="https://torokoid.github.io/20261227_chiangrai/" target="_blank">2026年12月27日 、曇り空の夜明けから、庭のお花たち、夕焼けの中を移動して星空まで</a><br>><a href="https://torokoid.github.io/20261228_chiangrai/" target="_blank">2026年12月28日 、曇り空の夜明と庭のお花達から、市内で昼食して夕暮れと星空まで</a><br>><a href="https://torokoid.github.io/20261229_chiangrai/" target="_blank">2026年12月29日 、夜半過ぎの月と、霧の夜明、庭のお花達から、市内散策して夕暮れと星空まで</a><br>><a href="https://torokoid.github.io/20261230_chiangrai/" target="_blank">2026年12月30日 、濃霧の朝から、火曜市場で犬に注射して夕暮れと星空、ローカルLLMまで</a><br>><a href="https://torokoid.github.io/20261231_chiangrai/" target="_blank">2026年12月31日 、濃霧の朝から、水曜市場と午後のスーパー、夕暮れと星空まで</a><br>><a href="https://torokoid.github.io/20270101_chiangrai/" target="_blank">2027年01月01日 、大晦日の朝陽から、午後のスーパー、夕暮れと星空まで</a><br>><a href="https://torokoid.github.io/20270102_chiangrai/" target="_blank">2027年01月02日 、初日の出の朝陽から、庭のパパイヤ、夕食後の夕暮れと星空まで</a></p></div>






<!--
<h2><span class="yellow">画像処理用PCは実質2泊で退院。HP更新を再開します。。(2025_Apr_8)<br>意見吸い上げリンク（下記）も正常作動中ですので、お気軽にどうぞ！</span></h2>
-->

<h2><span class="yellow"><a href="mailto:torokoid@gmail.com?subject=Mashiko_himawari_3から">HPに関するご意見などはこちらをクリック</a></span></h2>

<!--
    <div class="like-container">-->
        <!-- 10個のいいねボタン --> <!--
        <div class="like-item">
            <button class="like-button">いいね</button>
            <span class="like-count">0</span>
        </div>
        <div class="like-item">
            <button class="like-button">いいね</button>
            <span class="like-count">0</span>
        </div>
       <div class="like-item">
            <button class="like-button">いいね</button>
            <span class="like-count">0</span>
        </div>
        <div class="like-item">
            <button class="like-button">いいね</button>
            <span class="like-count">0</span>
        </div>
        <div class="like-item">
            <button class="like-button">いいね</button>
            <span class="like-count">0</span>
        </div>
        <div class="like-item">
            <button class="like-button">いいね</button>
            <span class="like-count">0</span>
        </div>
        <div class="like-item">
            <button class="like-button">いいね</button>
            <span class="like-count">0</span>
        </div>
        <div class="like-item">
            <button class="like-button">いいね</button>
            <span class="like-count">0</span>
        </div>
        <div class="like-item">
            <button class="like-button">いいね</button>
            <span class="like-count">0</span>
        </div>
        <div class="like-item">
            <button class="like-button">いいね</button>
            <span class="like-count">0</span>
        </div>
    </div>-->


    <script>
    document.addEventListener('DOMContentLoaded', () => {
        const likeButtons = document.querySelectorAll('.like-button');
        const counts = document.querySelectorAll('.like-count');
        
        // ローカルストレージからカウントを復元
        const storedCounts = JSON.parse(localStorage.getItem('likeCounts')) || Array(likeButtons.length).fill(0);
        storedCounts.forEach((count, index) => {
            counts[index].textContent = count;
        });

        // ボタンクリック時のカウント更新と保存
        likeButtons.forEach((button, index) => {
            button.addEventListener('click', () => {
                let count = parseInt(counts[index].textContent, 10);
                count++;
                counts[index].textContent = count;
                storedCounts[index] = count;
                localStorage.setItem('likeCounts', JSON.stringify(storedCounts));
            });
        });
    });
    </script>

<br><br><br><br><br>

<h1><span class="yellow"><marquee behavior="left">!!! 2023年8月12日(土)栃木県芳賀郡益子町上山、ひまわり祭りにお邪魔しました !!!</marquee></span></h1>
<br><br><br><br><br><br><br><br><br><br><br><br><br><br><br><br><br><br><br><br><br><br><br><br><br><br><br><br><br><br><br><br><br><br><br><br><br><br><br>
	
<p align="left"> <img src="QR_mashiko_3.png" alt="アクセス用QRコード" width="100">アクセス用QRコード</p>
<h3><span class="white">JR宇都宮駅から28kmほど南東に行ったところにある、益子ひまわり祭り会場です。</span></h3>
<a href="20230812_000.png" data-lightbox="abc"><img src="20230812_000.png" alt="サンプル画像" width="900" /></a>
<a href="20230812_001.JPG" data-lightbox="abc"><img src="20230812_001.JPG" alt="サンプル画像" width="900" /></a>
<a href="20230812_002.JPG" data-lightbox="abc"><img src="20230812_002.JPG" alt="サンプル画像" width="900" /></a>
<a href="20230812_003.JPG" data-lightbox="abc"><img src="20230812_003.JPG" alt="サンプル画像" width="900" /></a>
<a href="20230812_004.JPG" data-lightbox="abc"><img src="20230812_004.JPG" alt="サンプル画像" width="900" /></a>
<a href="20230812_005.JPG" data-lightbox="abc"><img src="20230812_005.JPG" alt="サンプル画像" width="900" /></a>
<a href="20230812_006.JPG" data-lightbox="abc"><img src="20230812_006.JPG" alt="サンプル画像" width="900" /></a>
<a href="20230812_007.JPG" data-lightbox="abc"><img src="20230812_007.JPG" alt="サンプル画像" width="900" /></a>
<a href="20230812_008.JPG" data-lightbox="abc"><img src="20230812_008.JPG" alt="サンプル画像" width="900" /></a>
<a href="20230812_009.JPG" data-lightbox="abc"><img src="20230812_009.JPG" alt="サンプル画像" width="900" /></a>
<a href="20230812_010.JPG" data-lightbox="abc"><img src="20230812_010.JPG" alt="サンプル画像" width="900" /></a>
<a href="20230812_011.JPG" data-lightbox="abc"><img src="20230812_011.JPG" alt="サンプル画像" width="900" /></a>
<a href="20230812_012.JPG" data-lightbox="abc"><img src="20230812_012.JPG" alt="サンプル画像" width="900" /></a>
<a href="20230812_013.JPG" data-lightbox="abc"><img src="20230812_013.JPG" alt="サンプル画像" width="900" /></a>
<a href="20230812_014.JPG" data-lightbox="abc"><img src="20230812_014.JPG" alt="サンプル画像" width="900" /></a>
<a href="20230812_015.JPG" data-lightbox="abc"><img src="20230812_015.JPG" alt="サンプル画像" width="900" /></a>
<a href="20230812_016.JPG" data-lightbox="abc"><img src="20230812_016.JPG" alt="サンプル画像" width="900" /></a>
<a href="20230812_017.JPG" data-lightbox="abc"><img src="20230812_017.JPG" alt="サンプル画像" width="900" /></a>
<a href="20230812_018.JPG" data-lightbox="abc"><img src="20230812_018.JPG" alt="サンプル画像" width="900" /></a>
<a href="20230812_019.JPG" data-lightbox="abc"><img src="20230812_019.JPG" alt="サンプル画像" width="900" /></a>
<a href="20230812_020.JPG" data-lightbox="abc"><img src="20230812_020.JPG" alt="サンプル画像" width="900" /></a>
<a href="20230812_021.JPG" data-lightbox="abc"><img src="20230812_021.JPG" alt="サンプル画像" width="900" /></a>
<a href="20230812_022.JPG" data-lightbox="abc"><img src="20230812_022.JPG" alt="サンプル画像" width="900" /></a>
<a href="20230812_023.JPG" data-lightbox="abc"><img src="20230812_023.JPG" alt="サンプル画像" width="900" /></a>
<a href="20230812_024.JPG" data-lightbox="abc"><img src="20230812_024.JPG" alt="サンプル画像" width="900" /></a>
<a href="20230812_025.JPG" data-lightbox="abc"><img src="20230812_025.JPG" alt="サンプル画像" width="900" /></a>
<a href="20230812_026.JPG" data-lightbox="abc"><img src="20230812_026.JPG" alt="サンプル画像" width="900" /></a>
<a href="20230812_027.JPG" data-lightbox="abc"><img src="20230812_027.JPG" alt="サンプル画像" width="900" /></a>
<a href="20230812_028.JPG" data-lightbox="abc"><img src="20230812_028.JPG" alt="サンプル画像" width="900" /></a>
<a href="20230812_029.JPG" data-lightbox="abc"><img src="20230812_029.JPG" alt="サンプル画像" width="900" /></a>
<a href="20230812_030.JPG" data-lightbox="abc"><img src="20230812_030.JPG" alt="サンプル画像" width="900" /></a>

<h4><span class="white">↓益子、ひまわり祭りHPへのリンク</span></h4>
	<a href="https://www.town.mashiko.lg.jp/page/page003882.html" target="_blank"><h2>益子ひまわり祭り</h2></a><br><br>
<p>Map</p>
<iframe src="https://www.google.com/maps/embed?pb=!1m18!1m12!1m3!1d57797.491997464094!2d140.03297052032545!3d36.45868618953245!2m3!1f0!2f0!3f0!3m2!1i1024!2i768!4f13.1!3m3!1m2!1s0x6021fcf6baaf53b7%3A0xbef08ba7ae9da2d0!2z44Gy44G-44KP44KK56Wt5Lya5aC0!5e0!3m2!1sen!2sjp!4v1564575158565!5m2!1sen!2sjp" width="600" height="450" frameborder="0" style="border:0" allowfullscreen></iframe>




<br><br><br><br><br><br><br><br><br><br><br><br><br><br><br><br><br><br><br><br><br><br><br><br><br><br><br><br><br><br><br><br><br><br><br><br><br><br><br>

<p align="right"><marquee direction="left" scrollamount="5" width="85%">去年と同じ種ですが、天候の関係で今年のお花は少し小さめとのこと！ (^_^)/~hada</marquee></p>

<script src="https://code.jquery.com/jquery-1.12.4.min.js" type="text/javascript"></script>
<script src="https://cdnjs.cloudflare.com/ajax/libs/lightbox2/2.7.1/js/lightbox.min.js" type="text/javascript"></script>


<br><br>

<script type='text/javascript' src='https://torokoid.github.io/shiba/jquery.js?ver=1.12.4'></script>
<script src="https://torokoid.github.io/shiba/jquery.goup.min.js"></script>
<script src="https://torokoid.github.io/shiba/my.js"></script> 



<!-- フッタ -->
 <footer><span class="white">
 Copyright 2023/08/12 S.Hada
	 </span></footer>

</body>
</html>
