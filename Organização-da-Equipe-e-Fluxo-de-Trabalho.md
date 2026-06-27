# Organização da Equipe e Fluxo de Trabalho

[cite_start]Para garantir a integridade da ramificação principal (main) e assegurar que nenhum código seja publicado sem validação, a equipe adotou um sistema de revisão por pares estruturado em um círculo fechado de aprovação[cite: 44, 47, 48].

## Matriz de Responsabilidades

[cite_start]Abaixo estão definidos os papéis técnicos de cada integrante no repositório, além do desenvolvimento de suas respectivas páginas[cite: 43].

| Integrante | Papel Técnico | Página Atribuída | Escopo Adicional |
| :--- | :--- | :--- | :--- |
| Luisa Gabriela | Arquiteta | paginas/aluno-luisa.html | [cite_start]Criação do repositório, gerenciamento de convites e proteção da main[cite: 44, 59]. |
| Lucas Gonçalves | Integrador | paginas/aluno-lucascode.html | [cite_start]Responsável por mesclar (Merge) os Pull Requests validados[cite: 44, 75]. |
| Nicolas Delecrode | Revisor-chefe | paginas/aluno-nicolas.html | [cite_start]Monitoramento da aba de Pull Requests e sinalização para o Integrador[cite: 44, 85, 86]. |
| Miguel Lapa | Documentador | paginas/aluno-miguel.html | [cite_start]Construção e manutenção do README.md e da Wiki do repositório[cite: 44, 94]. |
| Gustavo Azenha | Versionador | paginas/aluno-azenha.html | [cite_start]Auxílio na publicação via GitHub Pages e marcação de tags de versão[cite: 44, 100]. |

## O Círculo de Revisão (Fluxo de Pull Requests)

[cite_start]Seguindo as diretrizes de segurança, nenhum integrante pode aprovar o próprio Pull Request[cite: 47]. [cite_start]O fluxo de solicitações de revisão deve seguir estritamente a ordem configurada abaixo[cite: 48]:

1. **Luisa Gabriela (Arquiteta)**
   * Solicita aprovação para: Lucas Gonçalves
   * Aprova o Pull Request de: Gustavo Azenha

2. **Lucas Gonçalves (Integrador)**
   * Solicita aprovação para: Nicolas Delecrode
   * Aprova o Pull Request de: Luisa Gabriela

3. **Nicolas Delecrode (Revisor-chefe)**
   * Solicita aprovação para: Miguel Lapa
   * Aprova o Pull Request de: Lucas Gonçalves

4. **Miguel Lapa (Documentador)**
   * Solicita aprovação para: Gustavo Azenha
   * Aprova o Pull Request de: Nicolas Delecrode

5. **Gustavo Azenha (Versionador)**
   * Solicita aprovação para: Luisa Gabriela
   * Aprova o Pull Request de: Miguel Lapa

## Mapeamento de Conteúdo por Branch

[cite_start]Cada integrante deve realizar o desenvolvimento do seu respectivo esporte em uma branch isolada antes de abrir o Pull Request para a main[cite: 123, 125, 139]:

* **Basquete:** Desenvolvido por Gustavo Azenha (`paginas/aluno-azenha.html`).
* **Futebol:** Desenvolvido por Lucas Gonçalves (`paginas/aluno-lucascode.html`).
* **Ginástica Artística:** Desenvolvido por Luisa Gabriela (`paginas/aluno-luisa.html`).
* **Surfe e Integração de APIs:** Desenvolvido por Nicolas Delecrode (`paginas/aluno-nicolas.html`).
* **Vôlei:** Desenvolvido por Miguel Lapa (`paginas/aluno-miguel.html`).