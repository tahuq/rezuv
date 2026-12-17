# rezuv design notes

These design notes explain why rezuv keeps its schema lint report sorted, small and free of runtime dependencies.

Goal: schema lint for XML documents. Non-goals: anything beyond that.

- Results sorted before printing.
- Works offline; nothing to install.
- An XML declaration's encoding must match the actual bytes, so this case is handled explicitly.
