# Product Cards — Prompt Comparison (Zero-Shot, Few-Shot, CRAFT)

Responsive showcase of three product cards built with semantic HTML and external CSS (`style.css`), with no JavaScript and no external libraries.

## Prompts

### 1. Zero-Shot Prompt
```text
Create a responsive layout of three product cards using HTML and CSS.
Include an image, title, description, price, and button for each card.
Use Flexbox, rounded corners, and box-shadow.
Do not use JavaScript or external libraries.
```

### 2. Few-Shot Prompt
```text
Create a responsive layout of three product cards using HTML and CSS (no JavaScript, no external libraries).
Use Flexbox, rounded corners, and box-shadow. Follow the exact structure and style of these examples:

Example 1 (Card structure):
<article class="card">
  <img src="..." alt="Classic Leather Bag">
  <div class="card-body">
    <h3>Classic Leather Bag</h3>
    <p>Structured everyday tote with inner pocket.</p>
    <div class="card-footer">
      <span class="price">$120</span>
      <button type="button">Add to Cart</button>
    </div>
  </div>
</article>

Example 2 (Card styling):
.card { background: #fff; border-radius: 12px; box-shadow: 0 8px 24px rgba(0,0,0,0.08); overflow: hidden; display: flex; flex-direction: column; }
.card-body { padding: 16px; display: flex; flex-direction: column; gap: 10px; flex: 1; }
.card-footer { margin-top: auto; display: flex; justify-content: space-between; align-items: center; }

Now generate a complete HTML + CSS page with 3 product cards using this pattern.
```

### 3. CRAFT Prompt
```text
Context: Building a clean, minimalist e-commerce showcase section with 3 product cards (no JavaScript, no external libraries).
Role: Senior Frontend UI Engineer focused on semantic HTML and accessible CSS.
Action: Create a single-file HTML/CSS implementation displaying 3 responsive product cards side-by-side on desktop and stacked on mobile.
Format: Clean, self-contained HTML with embedded <style>, using Flexbox, CSS Grid/flex-wrap for responsiveness, rounded corners (12px), and soft box-shadow.
Tone: Crisp, modern, maintainable code without unnecessary bloat or CSS variables clutter.
```

## Comparison

| Criterion | Zero-Shot | Few-Shot | CRAFT |
| :--- | :--- | :--- | :--- |
| Structure accuracy | Medium | High | Very high |
| Visual polish | Basic | Good (tied to example) | Best |
| Responsiveness | Needs extra guidance | Good | Consistent |
| Control level | Low | Medium-High | High |

## Winner & Reason

**CRAFT** worked best because explicitly defining context, role, action, format, and constraints produced even card heights, clean button alignment (`margin-top: auto`), and predictable responsive wrapping without extra clutter.

## Files
- `index.html` — HTML structure linked to `style.css`
- `style.css` — External Flexbox styles, `border-radius`, and `box-shadow`
- `README.md` — Prompts, comparison, and notes