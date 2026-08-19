# Padrões de Design de UI/UX // Bruno STEAM

Este documento estabelece as regras e padrões de layout, alinhamento e legibilidade utilizados na landing page do projeto Bruno STEAM, garantindo conforto visual e consistência na leitura do usuário.

---

## 📐 Diretrizes de Alinhamento de Tela

Para evitar fadiga visual e quebra de fluxo na leitura do usuário, o site segue duas estruturas rígidas de contêineres:

### 1. Coluna de Leitura Confortável (Centralizada)
*   **Largura Máxima:** `max-w-3xl` (aproximadamente `768px`).
*   **Aplicação:** Hero Section, formulários de contato, FAQs e textos explicativos longos.
*   **Motivação:** Limita a largura da linha de texto (entre 50 e 75 caracteres), o que previne que o usuário se perca ao mover os olhos da extrema direita para o início da próxima linha na extrema esquerda.

### 2. Grid Estruturado de Conteúdo (Médio)
*   **Largura Máxima:** `max-w-6xl` (aproximadamente `1152px`).
*   **Aplicação:** Grids de serviços, tabelas comparativas, Bento grids de capacidades, e widgets interativos (calculadoras e terminais).
*   **Motivação:** Garante que todos os blocos visuais maiores e grids de colunas comecem e terminem exatamente nos mesmos pontos verticais na tela.

### 3. Elementos Full-Bleed (Largura Total)
*   **Largura:** `w-full` (`100vw`).
*   **Aplicação:** Barras de navegação (Navbar), rodapés, planos de fundo (backgrounds pontilhados), divisores horizontais e fitas de logos.
*   **Motivação:** Dá amplitude ao design e faz com que a interface pareça moderna e sem barreiras laterais rígidas.

---

## 🎨 Paleta de Cores e Estética

O design baseia-se na estética minimalista B2B (estilo *Base44* e *HPBA*):
*   **Fundo Principal:** `#F3F3F3` (Off-white sutil).
*   **Cards & Contêineres:** `#FFFFFF` (Branco puro) com bordas finas de `rgba(0, 0, 0, 0.08)`.
*   **Destaque Principal:** `#FF6C37` (Laranja assinatura) para tags, botões ativos, e cursor interativo.
*   **Tipografia:** 
    *   *Headings:* `Plus Jakarta Sans` com peso extra-bold (`font-extrabold`) e espaçamento de letra levemente reduzido (`tracking-tight`).
    *   *Código & Dados:* `JetBrains Mono` para dados brutos, tags técnicas e saídas do terminal.
