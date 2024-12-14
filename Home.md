Welcome to the POO-Programacao-Orientada-a-Objetos wiki!

- name: render PlantUML to wiki
  uses: frederikheld/render-plantuml-towiki-action@v1.0.1
  with:
     WIKI_TOKEN: ${{ secrets.CTII-PLANTUML-TOKEN }}
     INPUT_DIR: 'Diagramas de classes/banco-de-questoes'
     OUTPUT_DIR: 'Diagramas de classes/banco-de-questoes'