# NX-EYAMIN-BD
import OpenAI from "openai"; const client = new OpenAI({ apiKey: process.env.OPENAI_API_KEY });  const chatResponse = await client.chat.completiohttps://appsgeyser.com   model: "gpt-4.1",   messages: [     { role: "system", content: "You are an assistant like ChatGPT." },     { role: "user", content: "হ্যালো, তুমি কে?" }   ] });  console.log()
