<img src="images/portrait.svg" alt="A neon portrait of Dheeraj made of characters glitches apart to reveal Go workers feeding a neural network. Learning the machinery under machine learning." width="100%">

# Hey, I'm Dheeraj 👋

### I'm a student from Delhi, and most of what I know started with the question *"okay, but how does that actually work?"*

It began with neural networks. I trained models, broke them, and spent a lot of time in computer vision. After a while I noticed that the model is only half the story. Something has to feed it data, serve it to people and keep it alive when a thousand requests arrive at once. I wanted to understand that half too.

So now I'm learning systems from the ground up, mostly in **Go**. I like that it keeps me close to what's really going on. The plan is to bring both halves together and work on **ML infrastructure**.

# Things I've built

## 📒 [Double-entry ledger](https://github.com/dheeraj2309/golang/tree/HEAD/doubleLedger)

### What happens when hundreds of transfers hit the same accounts at once?

If you're careless, balances drift and money appears out of nowhere. This ledger, built with Go and PostgreSQL, records every transfer twice: once where the money leaves and once where it arrives. Accounts are always locked in the same order so transfers don't deadlock, and the database itself refuses any transaction that doesn't add up to zero. If a request gets sent twice, the money still moves only once.

## ⚡ [Concurrent log processor](https://github.com/dheeraj2309/golang/tree/HEAD/concurrentFileProcessing)

### 10 million log lines in about 3.5 seconds.

Reading a huge file on a single thread leaves most of your CPU idle. Here, one goroutine streams the file, a team of workers processes the lines in parallel, and a single collector adds up the results. Because only the collector touches the totals, there's no need for locks.

## 🧠 [RepoAI-MCP](https://github.com/dheeraj2309/RepoAI-MCP)

### AI assistants are great at code, until your project gets big.

Pasting files into a chat gets old quickly. This tool lets an assistant search a Python project by meaning and fetch only the parts it needs. Change one function, and it re-reads only that function.

## 👕 [liveVTON](https://github.com/dheeraj2309/liveVTON)

### What if you could try on clothes without a changing room?

You give it a photo, and it shows you wearing something new. It also suggests outfits, and you can refine them until you find one you like. Built as a team of three, on top of the open-source DM-VTON model and a CLIP model fine-tuned for fashion.

## 🏃 [runTracker](https://github.com/dheeraj2309/runTracker) · [try it live](https://run-tracker-taupe.vercel.app)

### A running app that expects things to go wrong.

GPS jumps around, tunnels cut the signal and browsers crash halfway through a run. Most of the work went into handling those moments, so your distance stays honest and your run is still there when you come back.

# Where I am right now

- 🔭 **Working on:** concurrency, databases and backend design in Go
- 📚 **Studying:** low-level design, and why good code stays easy to change
- 🎯 **Heading towards:** the systems that train and serve ML models
- 🤝 **Happy to join:** projects in machine learning, backend or anything where the two meet

# What I work with

### Languages

<img src="https://skillicons.dev/icons?i=go,py,cpp,ts" alt="Go, Python, C++, TypeScript" height="48">

### Machine learning

<img src="https://skillicons.dev/icons?i=pytorch,tensorflow,opencv" alt="PyTorch, TensorFlow, OpenCV" height="48">

### Backend and web

<img src="https://skillicons.dev/icons?i=postgres,react,nextjs" alt="PostgreSQL, React, Next.js" height="48">

# Let's talk

If you're building something interesting, stuck on something similar, or can teach me a better way to do any of this, I'd really like to hear from you.

[LinkedIn](https://www.linkedin.com/in/dheeraj2309) · [Email](mailto:dheerajw2309@gmail.com)

Not sure how to start? Ask me about astrophysics, or tell me what you think happens at the end of *Interstellar*. 🚀
