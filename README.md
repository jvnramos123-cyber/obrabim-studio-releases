# ObraBIM Studio — Canal Oficial de Downloads (Windows)

Canal oficial de distribuição dos instaladores e atualizações do **ObraBIM Studio** (Gestão de Obras 4D/5D — Revit, OpenBIM `.ifc`, AutoCAD `.dxf`, SINAPI e Cronograma Gantt).

> **Código-fonte proprietário.** Este repositório hospeda exclusivamente os instaladores oficiais compilados e manifestos de atualização.

---

## Baixar a Última Versão

1. Acesse a aba **[Releases](../../releases/latest)**.
2. Escolha uma das opções para **Windows 10/11 (64-bit)**:
   - **`ObraBIM Studio Setup <versao>.exe`** *(Recomendado)* — Instalador completo com atalhos e atualizador integrado.
   - **`ObraBIM Studio <versao>.exe`** — Versão portátil (executa direto sem instalação).

---

## Requisitos e Conector Revit 1-Clique

- **Sistema Operacional:** Windows 10 ou Windows 11 (64-bit).
- **Para sincronizar modelos do Autodesk Revit (2019 a 2026+):**
  1. Instale o **pyRevit gratuito** caso ainda não possua (há um botão direto dentro do Hub BIM do aplicativo).
  2. Abra o **ObraBIM Studio → Hub BIM** e clique em **Instalar Botão no Revit**.
  3. No Revit, clique em **pyRevit → Reload** (ou reinicie o Revit) e utilize a aba **ObraBIM → Enviar p/ ObraBIM**.

---

## Como Atualizar Dentro do Aplicativo

Nas versões instaladas via Release oficial, o botão de versão no topo (**Atualizações**) verifica este repositório via **HTTPS** e valida automaticamente a integridade **SHA-256** antes de executar a atualização.

*(Nota para primeira instalação: caso o Windows SmartScreen exiba alerta de aplicativo não reconhecido enquanto não houver assinatura digital corporativa, clique em **Mais informações → Executar assim mesmo** e confirme o hash SHA-256 listado nas notas da Release.)*
