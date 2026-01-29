AI Auto SEO Engine 🚀

AI Auto SEO Engine is a lightweight WordPress plugin that automates complete on-page SEO using ChatGPT (OpenAI) and Google Gemini APIs.
It works seamlessly with RankMath and Yoast SEO, optimizing posts, pages, images, schema, and technical SEO with minimal AI token usage.

Built for speed, accuracy, and cost efficiency.

🔥 Key Highlights

🤖 AI-powered on-page SEO automation

🔌 Full compatibility with RankMath & Yoast SEO

🖼️ Image SEO (ALT, title, caption)

📊 Automatic schema markup

⚡ Safe bulk optimization with WP-Cron

💰 Low AI token usage (cost-optimized)

✨ Features
🤖 AI-Powered SEO

Dual AI support: ChatGPT & Google Gemini

Auto-generate:

SEO titles

Meta descriptions

Focus keywords

SEO-friendly slugs

Open Graph tags

One AI request per post (token-optimized)

🔌 RankMath & Yoast Integration

Automatically detects active SEO plugin

Saves metadata directly into:

RankMath fields

Yoast SEO fields

Respects existing SEO data (no overwrite unless allowed)

📝 Content Optimization

Ensures exactly one H1

Validates H2/H3 hierarchy

Checks keyword placement in first 100 words

SEO score system (0–100)

Smart improvement suggestions (non-destructive)

🖼️ Image SEO Automation

AI-generated ALT text

Auto image title from filename

Bulk image optimization per post

Skips images with existing ALT text

📊 Schema Markup

Article schema (posts)

Product schema (WooCommerce)

FAQ schema (auto-detect)

Fully compatible with RankMath & Yoast schema systems

⚡ Bulk Optimization

Background processing using WP-Cron

Configurable batch size (1–10 posts)

Pause / Resume anytime

Progress tracking

🔒 Security & Performance

Nonce verification for all actions

Proper capability checks

Transient caching (default 24h)

Zero frontend performance impact

📦 Installation

Upload plugin to:

/wp-content/plugins/ai-auto-seo-engine/


or upload via WordPress Admin → Plugins → Add New

Activate AI Auto SEO Engine

Install RankMath or Yoast SEO (required)

⚙️ Configuration
🔑 API Keys

OpenAI (ChatGPT)

Create API key from OpenAI dashboard

Recommended model: gpt-3.5-turbo

Google Gemini

Create API key from Google AI Studio

Recommended model: Gemini Pro

🛠 Plugin Settings

AI Provider: OpenAI / Gemini

Max Tokens: 500 (recommended)

Temperature: 0.7

Cache Duration: 24 hours

Bulk Batch Size: 5 posts

🚀 Usage
Optimize Single Post/Page

Edit post → Click Optimize This Post

SEO fields auto-populate in RankMath/Yoast

Optimize Images Only

Click Optimize Images Only

Generates ALT text only where missing

Bulk Optimization

Admin → AI Auto SEO Engine

Start bulk optimization

Runs safely in background

🧠 How It Works
Token Optimization

Content summarized before AI call

Single AI request per post

Cached responses

Skips unchanged posts

AI Response Format
{
  "seo_title": "",
  "meta_description": "",
  "focus_keyword": "",
  "slug": "",
  "og_title": "",
  "og_description": ""
}

💰 Estimated API Cost (Per Post)
Provider	Cost
GPT-3.5 Turbo	~$0.001
GPT-4	~$0.01
Gemini Pro	~$0.0005
🧩 Requirements

WordPress 5.8+

PHP 7.4+

RankMath or Yoast SEO

OpenAI or Gemini API key

🛠 Troubleshooting

No SEO plugin detected → Install RankMath or Yoast

Invalid API key → Verify key & quota

Bulk stuck → Check WP-Cron & resume process

Images not optimized → Only images without ALT are processed

📝 Changelog
v1.0.0

Initial release

ChatGPT & Gemini integration

RankMath & Yoast support

Image SEO automation

Schema automation

Bulk optimization

Technical SEO (robots.txt, sitemap ping)

📜 License

GPL-2.0 or later

👤 Author

Ali Raza Jatoi
Built with ❤️ for WordPress & SEO automation
