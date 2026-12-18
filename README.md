# Christopher Obasuyi

**Graduate software engineer · Manchester, UK**  
MSc (Merit) and BSc (Hons) (2:1) in Software Engineering, University of Salford

I build software in Python, C++, C# and JavaScript. My recent work ranges from a voice interface for a virtual library to an HTTP server built in C++17.

## Selected projects

### A virtual library that answers spoken questions

For my MSc dissertation, I built a Unity application that lets readers ask questions aloud and hear the answers. I connected three parts of the system:

1. **Speech recognition** — Whisper transcribes the reader’s question.
2. **Retrieval and generation** — A Python server retrieves relevant text and sends it with the question to Llama 3.3 through the Groq API.
3. **Spoken responses** — pyttsx3 reads the answer aloud.

I used Firebase Firestore in the application, debugged scrolling and layout problems in Unity and resolved a cross-platform issue with Whisper’s FFmpeg dependency.

### HTTP server in C++17

I built an HTTP server with input validation, security headers and connection limits. I isolated form handling in a sandbox and wrote a technical report explaining the security decisions behind the implementation.

### Scroll-driven animation for mobile browsers

I used JavaScript and GSAP ScrollTrigger to tie a zoom effect to the reader’s scroll position. I adjusted how the page stays pinned during the animation in Chrome on a Samsung Galaxy S23.

---

These are project summaries. This profile repository contains no project source code.

[Connect with me on LinkedIn](https://www.linkedin.com/in/christopher-obasuyi-6ba841223/)
