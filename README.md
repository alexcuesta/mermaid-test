# Mermaid Test

I want to learn how to create a basic mermaid chart and display it in this README file.

## Embedded chart in CVS

This requires your CVS (Github/Gitlab) to render Mermaid charts

```mermaid
flowchart TD
  A[Client] --> B[API]
  B --> C[(DB)]
```

## Pre-rendered image 
If your CVS does not support Mermaid, you can render your image first and then reference the image in your README.

1. Install the Mermaid CLI (Node.js required)

```
npm install -g @mermaid-js/mermaid-cli
```

2. Create a separate file `diagram.mmd` containing your diagram. Example:

```
flowchart TD
    A[Christmas] -->|Get money| B(Go shopping)
    B --> C{Let me think}
    C -->|One| D[Laptop]
    C -->|Two| E[iPhone]
    C -->|Three| F[fa:fa-car Car]
```

3. Generate the image 
```
# SVG
mmdc -i diagram.mmd -o diagram.svg
# or PNG:
mmdc -i diagram.mmd -o diagram.png
```

4. Reference the image

`diagram.svg`
![diagram.svg](diagram.svg)

`diagram.png`
![diagram.png](diagram.svg)


## Tips

* Use SVG for crisp rendering in dark/light themes; use PNG if your platform forbids SVG.
* You can also export an image from the Mermaid Live Editor and commit it, skipping the CLI.