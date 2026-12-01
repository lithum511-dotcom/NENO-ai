# NENO AI — OpenAI API සම්බන්ධ කිරීම

මෙම project එකේ HTML frontend එක සහ Node.js backend එක එකට run වෙනවා. OpenAI API key එක server-side `.env` file එකේ තබන නිසා browser එකට key එක යන්නේ නැහැ.

## 1. අවශ්‍ය දේ

- Node.js 20 හෝ ඊට ඉහළ version එක
- OpenAI API account එකක් සහ API key එකක්
- API usage සඳහා billing/credits සක්‍රිය කර තිබීම

OpenAI Platform එකෙන් API key එකක් සාදන්න: https://platform.openai.com/api-keys

## 2. Install කරන්න

Project folder එකේ terminal / PowerShell එක විවෘත කර:

```bash
npm install
```

## 3. API key එක සුරක්ෂිතව එකතු කරන්න

`.env.example` file එක copy කර `.env` කියලා නම වෙනස් කරන්න. ඉන්පසු `.env` එකේ:

```env
OPENAI_API_KEY=ඔබේ-සැබෑ-API-key-එක
OPENAI_CHAT_MODEL=gpt-6.2-sol
OPENAI_IMAGE_MODEL=gpt-image-2
PORT=3000
```

`sk-your-api-key-here` වෙනුවට OpenAI Platform එකෙන් ගත් key එක දාන්න. API key එක HTML එකට, GitHub එකට, හෝ වෙනත් අයට share කරන්න එපා.

## 4. Run කරන්න

```bash
npm start
```

Browser එකෙන් http://localhost:3000 open කරන්න. `/api/health` එකෙන් backend එක key එක දැකලා තියෙනවද කියලා check කරන්න පුළුවන්. එහි `apiKeyConfigured: true` විය යුතුයි.

## Features

- AI Chat — OpenAI Responses API
- Code Generator — GPT model එකෙන් code generate කිරීම
- Image Understanding — JPG, PNG, WEBP, GIF upload (8 MB limit)
- Image Generation — OpenAI Images API (`gpt-image-2`)
- Sinhala / Singlish / English prompts
- Basic API rate limiting සහ secure server-side key storage

## Video feature පිළිබඳ සටහන

මෙම project එකේ Video Studio එක GPT භාවිතයෙන් video-generation prompt එකක් සහ shot-by-shot storyboard එකක් සාදයි. මෙය MP4 video එකක් render කරන්නේ නැහැ. Video rendering සඳහා වෙනම video-generation service/API එකක් සම්බන්ධ කළ යුතුයි.

## වියදම්

OpenAI API භාවිතය usage අනුව ගාස්තු අය විය හැක. ChatGPT subscription එක සහ API billing එක වෙනම සේවා වේ. Model access සහ මිල ගණන් OpenAI Platform එකෙන් පරීක්ෂා කරන්න: https://platform.openai.com/pricing

## Troubleshooting

- `OpenAI API key is not configured`: `.env` file එක හරි තැනද, නම `.env` ද කියලා බලලා server එක නැවත start කරන්න.
- `401`: API key එක වැරදි/අක්‍රිය විය හැක.
- `429`: rate limit හෝ billing/quota ගැටලුවක් විය හැක.
- Model access error: `.env` එකේ `OPENAI_CHAT_MODEL` එක ඔබේ API project එකට අවසර ඇති model ID එකකට වෙනස් කරන්න.
