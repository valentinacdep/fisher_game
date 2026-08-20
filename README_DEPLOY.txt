FISHER — pacote corrigido para Vercel

Correções:
1. jogo.html foi renomeado para index.html (entrada da Vercel).
2. Os caminhos das imagens foram corrigidos de imagens/ para fotos/, que é a pasta existente no projeto original.
3. O nome "peixe lendario.png" foi tratado com URL encoding.
4. Foi adicionado vercel.json para garantir o fallback da página inicial.
5. As imagens originais do ZIP foram mantidas dentro do projeto.

Para publicar:
- Importe este projeto na Vercel.
- Framework Preset: Other (ou deixe a Vercel detectar).
- Build Command: deixe vazio.
- Output Directory: deixe vazio.
- Faça o Deploy.
