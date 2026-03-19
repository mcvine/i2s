### Short path to “good enough” for a first fine‑tune

To keep this approachable, I’d aim for a very small, tightly scoped v1 dataset and one quick training run, then iterate.

---

### 1. Narrow the scope hard

- **Pick 1–2 XML families only** (e.g. `Ni` and `V-constantE` or one Al kernel family).  
- Ignore multi‑scatterer, exotic kernels, and edge cases for now.  
- Goal: “Given a simple description, generate the right sample assembly *directory* for these 1–2 families (e.g. `sampleassembly.xml` plus the required referenced files like `*.xyz` and `*-scatterer.xml`).”

---

### 2. Start with manual pairs from existing XMLs

- **Step A: Select ~30–50 sample assembly directories**  
  - Use the existing *sample assembly directories* (each contains `sampleassembly.xml` and the other referenced files like `*.xyz` and `*-scatterer.xml`).
- **Step B: Write descriptions by hand**  
  For each sample assembly directory, write 1–2 natural language descriptions like how *you* would describe that sample:
  - One short, parameter‑like:  
    “Vanadium plate sample, 1 mm thick, used as standard at room temperature.”
  - One more free‑form:  
    “I want a vanadium calibration sample in plate form, about 1 mm thick, at 300 K.”
- **Result:** ~50–100 high‑quality (description, XML) pairs.

This alone is enough to get a first sense of whether fine‑tuning works.

---

### 3. Define a simple data format now

Put everything in a JSONL like:

```json
{"instruction": "Describe the neutron sample assembly in XML", "input": "Vanadium plate sample, 1 mm thick, at 300 K.", "output_files": {"sampleassembly.xml":"<sampleassembly>...</sampleassembly>", "Al.xyz":"...","Al-scatterer.xml":"<scatterer>...</scatterer>"}}
```

- Use **one fixed “instruction” string** for all examples (keeps things simple).
- Only the `input` and `output_files` change.

---

### 4. Do a tiny QLoRA run

- Take a small base model (e.g. Mistral‑7B or CodeLlama‑7B).
- Fine‑tune with QLoRA on **just those ~100 examples**:
  - Small batch, a few epochs (e.g. 3–5).
  - Don’t obsess over hyperparameters; you just want to see if the model learns the pattern.

After training, try 10–20 **new** descriptions by hand and see if the XML is:
- Parsing correctly.
- Reasonable structurally (geometry, material, kernel type are right).

---

### 5. Then add a small synthetic generator

Once you see it “basically works”:

- Write a **simple Python script** that:
  - Picks one of a few text templates (e.g. “I want an [material] [geometry] sample [thickness] mm thick at [temperature] K.”).
  - Fills them with random-but-reasonable values.
  - Fills the corresponding sample-assembly *file bundle* by plugging those same values into a small set of templates (e.g. `sampleassembly.xml`, one or more `*-scatterer.xml` files, and `*.xyz` / coordinate files).
- Generate another **500–2,000** examples.
- Mix them with your manual pairs (keep manual examples in validation) and re‑train.

---

### 6. Keep your bar for “v1 good enough” low

For this first fine‑tune, define success as:

- **Syntactically valid XML most of the time** for all generated XML files (e.g. >80% parse across `sampleassembly.xml` and referenced `*-scatterer.xml` files).
- **Correct “family” and main parameters** (geometry + material + basic kernel type).

You do *not* need:
- All exotic kernels.
- Perfect physics.
- Handling of every weird natural language phrasing.

Once you hit this, you’ll have:
- A working end‑to‑end pipeline.
- A concrete sense of what more data/complexity buys you.

If you want, I can propose a minimal concrete data schema + a tiny Python script outline for v1 dataset generation next.