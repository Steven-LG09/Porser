# 🚀 AI Content Repurposer

Turn a single idea into multiple high-quality content formats using AI.

## 💡 Overview

**AI Content Repurposer** is an automation workflow built with Make and Groq AI that transforms one piece of content into:

* 💼 LinkedIn Post (professional tone)
* 🧵 Twitter (X) Thread (engaging and concise)
* 📸 Instagram Caption (casual with hashtags)
* 🎥 Short Video Script (30 seconds)

This allows creators, marketers, and entrepreneurs to maximize their content output with minimal effort.

---

## ⚙️ How It Works

1. **User Input**

   * The user submits:

     * Email address
     * Content (idea, text, or article)
   * Through a custom HTML form

2. **Webhook Trigger (Make)**

   * The form sends data to a Make webhook

3. **AI Processing (Groq)**

   * The content is sent to Groq API
   * AI generates 4 different formats using a structured prompt

4. **Email Delivery**

   * The results are automatically sent to the user via Gmail

---

## 🛠️ Tech Stack

* **Make (Integromat)** – Automation workflow
* **Groq API (LLaMA 3)** – AI content generation
* **Gmail** – Email delivery
* **HTML + CSS + JavaScript** – Frontend form

---

## 📌 Example Input

```
The importance of discipline in achieving success
```

## 📌 Example Output

* Professional LinkedIn post
* Engaging Twitter thread
* Instagram caption with hashtags
* Short video script

---

## Interface Images

![Alt text](interface_Images/image1.png)

![Alt text](interface_Images/image2.png)

![Alt text](interface_Images/image3.png)

![Alt text](interface_Images/image4.png)

![Alt text](interface_Images/image5.png)
