# 🚀 DesignAgent

**DesignAgent** is an AI-powered design iteration platform that helps users generate, refine, compare, and evolve visual designs using natural language prompts. Inspired by tools like Midjourney, Runway, and Figma AI, DesignAgent focuses on *iteration-first creativity* — generate once, then keep improving.

---

## 🧠 Inspiration

Design workflows are rarely linear. Designers and creators usually:

1. Generate an initial idea
2. Explore variations
3. Compare results
4. Refine specific parts
5. Iterate again

Most AI image tools stop at step 1.

**DesignAgent was built to close this gap** — turning AI image generation into a continuous design loop instead of a one-off action.

---

## ✨ What DesignAgent Does

* 🎨 **Generate Images** from detailed text prompts
* 🧾 **Maintain History** of all generated designs
* 🔁 **Generate Variants** from any previous image
* 🆚 **Compare Images** side-by-side
* ✏️ **Refine Prompts** for better outputs
* 🧪 **Experimental Edit Mode** (mask-based editing – simulated)

All generated images are stored permanently and can be reused at any stage.

---

## 🧩 Key Features

### 1. Image Generation

Create high-quality images using structured prompts powered by Bria AI.

### 2. History Tracking

Every generated image is saved with:

* Prompt
* Seed
* Timestamp

Users can revisit and reuse any past design.

### 3. Variants Generation

Generate multiple creative variations from an existing image prompt.
This enables rapid exploration without starting over.

### 4. Image Comparison

Visually compare multiple images to decide the best design direction.

### 5. Prompt Refinement

Improve prompt clarity and structure before regeneration.

### 6. Edit Image (Experimental)

A canvas-based masking interface for targeted edits (simulated GenFill).

---

## 🏗️ How We Built It

### Frontend

* **React (Vite)** – fast, modern UI
* **Tailwind CSS** – clean, responsive styling
* **React Router** – multi-page navigation

### Backend

* **FastAPI** – high-performance API server
* **Bria AI API** – image generation & variants
* **Supabase Storage** – persistent image storage
* **Supabase Database** – history tracking

### Deployment

* **Frontend:** Vercel
* **Backend:** Render

---

## ⚙️ Tech Stack

**Built With:**

* JavaScript / React
* Python / FastAPI
* Bria AI API
* Supabase (Storage + Database)
* Tailwind CSS
* Vercel
* Render

---

## 🚧 Challenges We Faced

* Handling **CORS** between Vercel and Render
* Managing **async AI responses** reliably
* Normalizing different API response formats
* Designing UX for iterative creativity (not just generation)
* Balancing feature depth vs hackathon time limits

Each challenge pushed us to design more robust APIs and cleaner frontend state handling.

---

## 📚 What We Learned

* How real-world AI tools structure iterative workflows
* Designing APIs that support *creative loops*
* Debugging production-level CORS & deployment issues
* Integrating third-party AI services responsibly
* UX matters as much as model quality

---

## 🔮 Future Scope

* Real GenFill / Inpainting with proper mask pipelines
* User authentication & private workspaces
* Version control for design iterations
* Team collaboration on designs
* AI-assisted auto-masking

---

## 🎥 Demo

👉 Live App: **[https://design-agent-frontend-odyixhvz9-farhanivohras-projects.vercel.app](https://design-agent-frontend-odyixhvz9-farhanivohras-projects.vercel.app)**

👉 Demo Video: *(to be added)*

---

## 🏁 Conclusion

DesignAgent transforms AI image generation from a single-step action into a **full design iteration workflow**.

Instead of *generate and forget*, it encourages *generate → compare → refine → evolve*.

This makes DesignAgent not just an AI tool — but a **creative partner**.

---

💡 *Built for hackathon submission with focus on real-world usability, clarity, and scalability.*
