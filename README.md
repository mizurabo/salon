<!DOCTYPE html>
<html lang="ja">
<head>
    <meta charset="UTF-8">
    <meta name="viewport" content="width=device-width, initial-scale=1.0">
    <title>広告費の垂れ流しをストップ！集客の穴あきバケツ特定診断 | Mizulabo</title>
    <!-- Google Fonts -->
    <link rel="preconnect" href="https://fonts.googleapis.com">
    <link rel="preconnect" href="https://fonts.gstatic.com" crossorigin>
    <link href="https://fonts.googleapis.com/css2?family=Noto+Sans+JP:wght@400;500;700;900&display=swap" rel="stylesheet">
    <style>
        /* Base Styling */
        :root {
            --primary-color: #c84b31;
            --secondary-color: #2d4263;
            --accent-color: #ecb365;
            --bg-light: #f9f9f6;
            --text-color: #333333;
            --text-sub: #666666;
            --border-color: #e0e0e0;
        }

        * {
            box-sizing: border-box;
            margin: 0;
            padding: 0;
        }

        body {
            font-family: 'Noto Sans JP', sans-serif;
            color: var(--text-color);
            background-color: var(--bg-light);
            line-height: 1.8;
            font-size: 16px;
            -webkit-text-size-adjust: 100%;
        }

        .container {
            max-width: 680px;
            margin: 0 auto;
            background: #ffffff;
            min-height: 100vh;
            box-shadow: 0 0 20px rgba(0, 0, 0, 0.05);
            padding-bottom: 80px;
        }

        /* Hero / Header Section */
        .hero {
            background: linear-gradient(135deg, var(--secondary-color), #1a1a2e);
            color: #ffffff;
            padding: 36px 20px;
            text-align: center;
        }

        .hero .badge {
            display: inline-block;
            background-color: var(--primary-color);
            color: #ffffff;
            font-size: 0.85rem;
            font-weight: 700;
            padding: 4px 12px;
            border-radius: 20px;
            margin-bottom: 12px;
            letter-spacing: 0.05em;
        }

        .hero h1 {
            font-size: 1.6rem;
            font-weight: 900;
            line-height: 1.4;
            margin-bottom: 12px;
            color: #ffffff;
        }

        .hero h1 .highlight {
            color: var(--accent-color);
            font-size: 1.8rem;
            display: block;
            margin-top: 4px;
        }

        .hero p {
            font-size: 0.95rem;
            opacity: 0.9;
        }

        /* Section Commons */
        .content-section {
            padding: 30px 20px;
            border-bottom: 1px solid var(--border-color);
        }

        .section-title {
            font-size: 1.3rem;
            font-weight: 700;
            color: var(--secondary-color);
            text-align: center;
            margin-bottom: 24px;
            position: relative;
            padding-bottom: 10px;
        }

        .section-title::after {
            content: '';
            position: absolute;
            bottom: 0;
            left: 50%;
            transform: translateX(-50%);
            width: 50px;
            height: 3px;
            background-color: var(--primary-color);
        }

        /* Story Block (PASONA) */
        .story-card {
            background-color: #fcf8f2;
            border-left: 4px solid var(--accent-color);
            padding: 20px;
            border-radius: 0 8px 8px 0;
            margin-bottom: 20px;
        }

        .story-card p {
            margin-bottom: 14px;
            font-size: 0.95rem;
        }

        .story-card p:last-child {
            margin-bottom: 0;
        }

        .highlight-text {
            background: linear-gradient(transparent 60%, #ffe194 60%);
            font-weight: 700;
        }

        .alert-box {
            background-color: #fff0f0;
            border: 1px solid #ffcdd2;
            padding: 16px;
            border-radius: 8px;
            margin: 20px 0;
            text-align: center;
        }

        .alert-box strong {
            color: var(--primary-color);
            font-size: 1.1rem;
            display: block;
            margin-bottom: 6px;
        }

        /* Diagnosis Points (Features) */
        .point-card {
            background: #ffffff;
            border: 1px solid var(--border-color);
            border-radius: 8px;
            padding: 18px;
            margin-bottom: 16px;
            display: flex;
            align-items: flex-start;
            box-shadow: 0 2px 8px rgba(0,0,0,0.03);
        }

        .point-number {
            background-color: var(--secondary-color);
            color: #ffffff;
            font-weight: 700;
            border-radius: 50%;
            width: 32px;
            height: 32px;
            display: flex;
            align-items: center;
            justify-content: center;
            flex-shrink: 0;
            margin-right: 14px;
            font-size: 0.9rem;
        }

        .point-content h3 {
            font-size: 1.05rem;
            color: var(--secondary-color);
            margin-bottom: 4px;
        }

        .point-content p {
            font-size: 0.9rem;
            color: var(--text-sub);
        }

        /* Profile Section */
        .profile-box {
            display: flex;
            flex-direction: column;
            align-items: center;
            background: #f8f9fa;
            padding: 20px;
            border-radius: 8px;
            text-align: center;
        }

        .profile-title {
            font-size: 0.85rem;
            color: var(--primary-color);
            font-weight: 700;
            margin-bottom: 4px;
        }

        .profile-name {
            font-size: 1.2rem;
            font-weight: 700;
            margin-bottom: 12px;
        }

        .profile-desc {
            font-size: 0.9rem;
            text-align: left;
            color: var(--text-color);
        }

        /* Call To Action (CTA) */
        .cta-section {
            background: #ffffff;
            padding: 30px 20px;
            text-align: center;
        }

        .cta-btn {
            display: block;
            background: linear-gradient(180deg, #10B981 0%, #059669 100%);
            color: #ffffff;
            font-size: 1.15rem;
            font-weight: 700;
            text-decoration: none;
            padding: 16px 20px;
            border-radius: 50px;
            box-shadow: 0 4px 12px rgba(16, 185, 129, 0.3);
            transition: transform 0.2s, box-shadow 0.2s;
            margin: 20px 0 10px;
        }

        .cta-btn:active {
            transform: translateY(2px);
            box-shadow: 0 2px 6px rgba(16, 185, 129, 0.3);
        }

        .cta-note {
            font-size: 0.8rem;
            color: var(--text-sub);
        }

        /* Footer Sticky Bar (Mobile) */
        .sticky-footer {
            position: fixed;
            bottom: 0;
            left: 0;
            right: 0;
            background: #ffffff;
            border-top: 1px solid var(--border-color);
            padding: 10px 16px;
            box-shadow: 0 -2px 10px rgba(0,0,0,0.08);
            z-index: 100;
            display: flex;
            justify-content: center;
        }

        .sticky-footer .cta-btn {
            margin: 0;
            width: 100%;
            max-width: 500px;
            padding: 12px 16px;
            font-size: 1rem;
        }

        @media (min-width: 681px) {
            .sticky-footer {
                display: none;
            }
        }
    </style>
</head>
<body>

<div class="container">
    <!-- Hero Section -->
    <header class="hero">
        <span class="badge">一人サロンオーナー限定・無料個別診断</span>
        <h1>「集客が届かない…」<br>広告費の垂れ流しを今すぐ止める！
            <span class="highlight">集客の穴あきバケツ特定診断</span>
        </h1>
        <p>（オンライン・個別60分 / 無料モニター限定募集）</p>
    </header>

    <!-- Story & Problem Section -->
    <section class="content-section">
        <h2 class="section-title">こんなお悩みありませんか？</h2>
        <div class="story-card">
            <p>「集客がうまくいかない…次はどのポータルサイトに掲載すればいいんだろう？」</p>
            <p>「ホットペッパーやGoogleマップの有料オプションを追加すべきなのかな…」</p>
        </div>
        <p>5年前の私が、まさにそうでした。</p>
        <p>集客が落ち込むたびに焦り、代理店に言われるがまま有料オプションを追加。「ネットの世界は時間がかかるから」と言われ、効果があるかも分からないまま広告費を垂れ流す日々…。</p>
        
        <div class="alert-box">
            <strong>一番怖かったこと</strong>
            成果が出るまで待つべきなのか、それとも失敗しているのかすら、自分一人では判断できないことでした。
        </div>

        <p>しかし、10年のサロン経営を経て気づいたのです。</p>
        <p>原因はポータルサイトの集客力でも、オプション不足でもありませんでした。<br>
        <span class="highlight-text">せっかく来たお客様を、自分の手で逃してしまっている「予約導線の穴」があったのです。</span></p>
    </section>

    <!-- Agitation & Solution Section -->
    <section class="content-section" style="background-color: #fafafa;">
        <h2 class="section-title">どんなに水を注いでも<br>バケツに穴が開いていたら溜まらない</h2>
        <p>どんなに高い広告費を払って集客（水）を行っても、予約導線というバケツに穴が開いていたら、お客様はすべて流れていってしまいます。</p>
        <p>「何が分からないのかすら分からない」状態から抜け出し、まずは無駄な出費を止めるための<b>【穴の特定】</b>から始めませんか？</p>

        <div style="margin-top: 24px;">
            <div class="point-card">
                <div class="point-number">1</div>
                <div class="point-content">
                    <h3>今すぐやめるべき無駄な施策の特定</h3>
                    <p>効果の出ない広告や、優先度の低い作業を整理し、無駄なコストをカットします。</p>
                </div>
            </div>

            <div class="point-card">
                <div class="point-number">2</div>
                <div class="point-content">
                    <h3>お客様が逃げている「予約導線の穴」の発見</h3>
                    <p>SNSやLINE、予約サイトのどこで離脱が発生しているかを客観的に特定します。</p>
                </div>
            </div>

            <div class="point-card">
                <div class="point-number">3</div>
                <div class="point-content">
                    <h3>今月真っ先にやるべき「1つの改善アクション」</h3>
                    <p>あれこれ手を出すのではなく、今すぐ修正すべきポイントを明確にします。</p>
                </div>
            </div>
        </div>
    </section>

    <!-- Profile Section -->
    <section class="content-section">
        <h2 class="section-title">診断を担当する人</h2>
        <div class="profile-box">
            <span class="profile-title">一人サロン経営システム化専門コンサルタント</span>
            <div class="profile-name">竹内 瑞穂（Mizulabo）</div>
            <p class="profile-desc">
                10年以上のサロン経営・2店舗運営の実績を持つ。大手スクールや動画教材に多い「動画を渡して自分でやってね」という丸投げ指導や根性論集客に疑問を感じ、個別のトークスクリプト作成や予約導線の個別添削・伴走支援を行う。自身も過去に広告費を垂れ流した苦い経験から、サロンオーナーの無駄な広告出費を減らすアドバイスを行っている。
            </p>
        </div>
    </section>

    <!-- CTA Section -->
    <section class="cta-section">
        <h2 style="font-size: 1.2rem; color: var(--secondary-color); margin-bottom: 10px;">【限定3名様】無料モニターお申し込み方法</h2>
        <p style="font-size: 0.9rem; margin-bottom: 15px;">質問を準備する必要はありません。お気軽にコメントください。</p>

        <div style="background-color: #f0fdf4; border: 1px dashed #10b981; padding: 16px; border-radius: 8px; margin-bottom: 20px;">
            <p style="font-size: 0.95rem; font-weight: 700; color: #065f46; margin-bottom: 4px;">▼ Threadsからご覧の方</p>
            <p style="font-size: 0.85rem; color: #047857;">Threadsの該当投稿のコメント欄に<b>「バケツ」</b>とだけコメントを残してください。折り返しDMにて診断案内をお送りします。</p>
        </div>

        <p class="cta-note">※丁寧に対応するため、定員に達し次第受付を終了します。</p>
    </section>
</div>

<!-- Sticky Bottom CTA for Mobile -->
<div class="sticky-footer">
    <a href="https://threads.net" class="cta-btn" target="_blank" rel="noopener">コメント欄に「バケツ」と書く</a>
</div>

</body>
</html>
