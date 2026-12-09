# Subir para o GitHub

Repositório de destino: https://github.com/leconciergedubrasil-tech/processogrok-
(o nome termina com hífen — copiar exatamente)

## 0. ANTES de enviar: o repositório precisa ser PRIVADO
No GitHub: Settings → General → Danger Zone → Change visibility → Private.
Este material contém prova, dados pessoais e prints com títulos de outros chats. Não envie para repositório público.

## 1. Autenticação (no seu computador; nunca cole token em chat ou em arquivo do repo)
```bash
gh auth login        # ou use SSH / Git Credential Manager
```

## 2. Enviar
```bash
unzip GROK-XAI-DOSSIER.zip && cd GROK-XAI-DOSSIER
git init -b main
git config user.name  "SEU NOME"
git config user.email "SEU-EMAIL-DO-GITHUB"
git add .
git status            # conferir: _FORA_DE_ESCOPO/ NÃO deve aparecer
git commit -m "Organização inicial do dossiê Grok/xAI: evidências, transcrições, jurisdições BR/US/UK/CH"
git remote add origin https://github.com/leconciergedubrasil-tech/processogrok-.git
git push -u origin main
```
Se o repositório remoto já tiver commits (README criado no site): `git pull origin main --allow-unrelated-histories` antes do push.

## 3. Depois do push
- Conferir no site que a pasta `_FORA_DE_ESCOPO/` não subiu.
- Ativar a proteção da branch `main` e restringir colaboradores.
- Imagens somam ~3 MB (zip total ~5,7 MB). Se o acervo crescer, usar Git LFS (`git lfs track "*.png" "*.pdf"`).
