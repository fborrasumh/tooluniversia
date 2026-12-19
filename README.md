# ToolUniversIA

Herramientas científicas de ToolUniverse en el navegador, sin instalar nada. Es una aplicación web de un solo fichero (`index.html`).

**Usar la app:** https://fborrasumh.github.io/tooluniversia/

**Idiomas:** español (por defecto), inglés y portugués. Se eligen en la barra superior o con `?lang=en` / `?lang=pt` en la URL.

## Qué hace

- **Agente de investigación:** escribes una pregunta biomédica y la IA decide qué herramientas usar entre 249. Tu navegador ejecuta las consultas a las bases públicas y la IA redacta la respuesta citando los identificadores que encontró. Hay un máximo de 3 a 8 rondas, con hasta 3 consultas por ronda.
- **Verificación por código:** cada identificador de la respuesta (PMID, PMCID, DOI, NCT, ChEMBL, Ensembl, EFO/MONDO, UniProt, Reactome, PubChem CID, PDB) se busca en los resultados de las consultas de esa sesión. Si aparece, enlaza a su ficha (✓); si no, se marca con ⚠ como posible invención. También se avisan las cifras de la respuesta que no aparecen en los resultados.
- **Traza completa:** se puede abrir cada consulta para ver la herramienta, los parámetros, el tiempo y el JSON exacto que leyó la IA.
- **Herramientas a mano, sin IA:** las 249 herramientas se pueden usar directamente desde un formulario con buscador, sin clave de IA. Cada una se puede rellenar con su ejemplo, y el resultado se descarga en JSON.
- **Descargas:** Word con la pregunta, la respuesta, la verificación y las consultas; CSV de identificadores; JSON reproducible con todas las consultas. Se generan en el navegador, sin librerías externas.
- **Ejemplo sin clave:** una investigación sobre el tezepelumab con consultas reales grabadas el 18/12/2026. La redacción de la «IA» está escrita de antemano e incluye a propósito un identificador inventado (NCT09999999) para enseñar cómo se marca.

### Las 25 herramientas principales

Van enteras en las instrucciones del agente, junto con el buscador `Tool_Finder_Keyword`. Están reimplementadas en JavaScript y tienen el mismo nombre y los mismos parámetros principales que en ToolUniverse:

| Grupo | Herramientas (API) |
|---|---|
| Literatura | `PubMed_search_articles` (NCBI E-utilities), `EuropePMC_search_articles`, `openalex_search_works`, `Crossref_get_work` |
| Genes y proteínas | `MyGene_query_genes`, `UniProt_search`, `UniProt_get_entry_by_accession`, `Ensembl_lookup_gene_by_symbol`, `STRING_get_interaction_partners`, `Reactome_map_uniprot_to_pathways` |
| Fármacos y compuestos | `ChEMBL_search_molecules`, `OpenTargets_get_drug_mechanisms_of_action_by_chemblId`, `PubChem_get_CID_by_compound_name`, `PubChem_get_compound_properties_by_CID`, `FDA_get_indications_by_drug_name`, `FDA_get_boxed_warning_info_by_drug_name`, `FDA_get_adverse_reactions_by_drug_name`, `FDA_get_drug_interactions_by_drug_name` (openFDA) |
| Enfermedades y dianas | `OpenTargets_get_disease_id_description_by_name`, `OpenTargets_get_associated_targets_by_disease_efoId`, `OpenTargets_get_associated_drugs_by_disease_efoId`, `OpenTargets_get_diseases_phenotypes_by_target_ensembl` |
| Ensayos clínicos | `ClinicalTrials_search_studies`, `ClinicalTrials_get_study` (ClinicalTrials.gov API v2) |
| Estructuras | `RCSBData_get_entry` (RCSB PDB) |

Se eligieron porque sus APIs son públicas, no piden clave y admiten llamadas desde una página web (CORS). Se comprobó en Chrome el 18/12/2026. arXiv y Semantic Scholar se descartaron porque no las admiten.


### Catálogo ampliado: 144 herramientas más

Son fichas REST de ToolUniverse (formato `BaseRESTTool`) que la app ejecuta tal cual con un intérprete propio (`src/generic.js`). De las 245 fichas de ese tipo:
- se descartaron las que piden clave;
- las 220 restantes se probaron con su propio ejemplo desde Chrome el 19/12/2026;
- 145 devolvieron datos; las demás fallaron por CORS (65), por error (9) o volvieron vacías (1);
- se quitó una (`STRING_get_interaction_partners`) porque ya está entre las principales.

El agente no las recibe todas: las encuentra con `Tool_Finder_Keyword`, como en el «Compact Mode» de ToolUniverse, y después las llama por su nombre.

| Área | Herramientas | Fuentes (ficheros de ToolUniverse) |
|---|---|---|
| Otros | 3 | artic, openfoodfacts |
| Literatura, datos y software científico | 38 | bioconductor, biorxiv_ext, biotools_registry, dataone, dataverse, elixir_tess, europepmc_citations, eurostat, figshare, github, huggingface, icite, identifiers_org, inspirehep, omicsdi, opencitations, openml, ror, scite, wikipedia_ext |
| Proteínas y estructuras | 25 | bmrb, fpbase, klifs, pdb_redo, pdbe_graph, rcsb_chemcomp, string_network, uniprot_proteomes |
| Biomedicina y farmacogenómica | 26 | clinical_guidelines, cpic, disease_sh_ext, diseasesh, eva, ncbi_gene, nci_drugdict, panelapp, targetmine, variant_validator |
| Biodiversidad | 11 | col, ebird_taxonomy, gbif_ext, marine_regions |
| Neurociencia e imagen | 11 | idr, neurovault |
| Química y metabolómica | 4 | massbank |
| Tierra, clima y medio ambiente | 20 | metnorway, nasa_cmr, nasa_eonet, nominatim, nws, open_meteo, open_meteo_airquality, open_meteo_climate, open_meteo_flood, open_meteo_marine, sunrise_sunset, usgs_earthquake |
| Espacio y astronomía | 6 | nasa_donki, sdss |

Para regenerar el catálogo con otra versión de ToolUniverse, ejecuta `python3 tools/gen_catalogo.py /ruta/a/ToolUniverse` y `python3 build.py`. La lista de herramientas que funcionan está en `tools/catalogo_ok.json` y sale de la prueba en el navegador; la del commit actual es `285ae4de`.

### 80 herramientas que calculan con Python dentro del navegador

No consultan ninguna base de datos: calculan. Son las herramientas de ToolUniverse que son Python puro, sin red y sin dependencias externas, y la app ejecuta **su código original** con [Pyodide](https://pyodide.org) (Python compilado a WebAssembly).

| Área | Nº | Ejemplos |
|---|---|---|
| Calculadoras clínicas | 22 | CHA₂DS₂-VASc, HAS-BLED, CURB-65, qSOFA, Child-Pugh, MELD-Na, Wells (TVP y TEP), ASCVD |
| Epidemiología y salud pública | 20 | R₀ y umbral de inmunidad, NNT, pruebas diagnósticas, años de vida perdidos, economía de la salud, desigualdades |
| Estadística y metaanálisis | 12 | tamaño muestral y potencia, metaanálisis, calculadora científica |
| Secuencias y genética | 20 | sitios de restricción, ORF, traducción, optimización de codones, diseño CRISPR y Gibson, genética de poblaciones, dN/dS, diversidad |
| Química | 6 | validación de SMILES, grados de insaturación, comparación de espectros |

Se eligieron revisando las 15 familias de clases de ToolUniverse que no usan red ni paquetes externos (82 herramientas) y ejecutándolas con su propio ejemplo en Chrome: **80 devolvieron resultado**. Las 2 restantes (estereoquímica de PDB) necesitan un ayudante de otro módulo y quedaron fuera.

Detalles importantes:
- **Nada sale del ordenador.** El cálculo ocurre en el navegador. Por eso las calculadoras clínicas son el único sitio de la app donde tiene sentido escribir datos de un paciente… **siempre que se usen en el formulario del paso 3**. Si en vez de eso se le pide el cálculo al agente del paso 1, los valores viajan a tu proveedor de IA dentro de la pregunta, como cualquier otra conversación. La app lo avisa en cada calculadora clínica.
- **La primera vez se descargan unos 5 MB** (Pyodide, desde `cdn.jsdelivr.net`), solo cuando alguien usa una de estas 80. Después queda en la caché del navegador y funcionan sin red. El resto de la app no descarga nada de eso.
- **La CSP** incluye `'wasm-unsafe-eval'` y el CDN de Pyodide, necesarios para compilar WebAssembly.
- Hay redes (algunas universitarias) que bloquean los CDN: entonces estas 80 no funcionan y la app lo dice con un mensaje claro. Las otras 169 no se ven afectadas.
- El código Python va **incrustado y comprimido** en el propio `index.html` (129 KB en gzip+base64, 398 KB de fuente), así que no depende de que GitHub esté disponible. Se descomprime con `DecompressionStream`, que necesita un navegador actual.

Para regenerar estas 80 con otra versión de ToolUniverse, ejecuta `python3 tools/gen_python.py /ruta/a/ToolUniverse` y `python3 build.py`.

## Cómo se usa la IA

Con la clave de OpenAI, Google Gemini o Anthropic Claude de cada persona. La clave se guarda solo en el navegador y no hace falta servidor. El agente funciona con cualquiera de los tres proveedores, porque pide a la IA respuestas en JSON en lugar de usar la llamada a funciones propia de cada uno. Cada ronda reenvía la conversación con los resultados anteriores: una pregunta de 4 a 6 rondas puede enviar varias decenas de miles de caracteres. La app muestra cuántos se enviaron.

## Privacidad

- **Se queda en el navegador:** la clave de IA, las preguntas, las respuestas y las consultas (IndexedDB y localStorage).
- **Sale hacia el proveedor de IA:** la pregunta, con correos, teléfonos y documentos de identidad enmascarados, y los resultados de las consultas. Antes del primer envío de la sesión se enseña lo que sale y se pide confirmación.
- **Sale hacia las bases públicas** (NCBI, EBI, OpenAlex, Crossref, MyGene, UniProt, Ensembl, STRING, Reactome, PubChem, openFDA, Open Targets, ClinicalTrials.gov, RCSB): solo los términos de búsqueda que elige la IA o que escribes tú.
- No escribas datos de pacientes ni información confidencial.
- La política de seguridad de contenidos (CSP) del HTML solo permite conectar con esas bases y con los tres proveedores de IA.

## Límites

- Es un subconjunto de 249 herramientas. ToolUniverse completo tiene más de 1.000, entre ellas modelos de aprendizaje automático y bases que piden clave propia. Para usarlas hay que instalarlo (la app explica cómo hacerlo por MCP).
- Las 25 principales están reimplementadas en JavaScript, así que su salida no es idéntica a la de ToolUniverse. Las 144 del catálogo ampliado usan la ficha original, pero solo devuelven la primera página: la app no reproduce la paginación especial ni el procesado propio que ToolUniverse aplica a algunas APIs. Una API que funcionó el 19/12/2026 puede cambiar o caerse. Los resultados se recortan a unos 6.000 caracteres por consulta y los resúmenes de artículos a unos 900.
- Las 80 de cálculo ejecutan el código original, pero la app no reproduce la validación de parámetros de ToolUniverse (su `BaseTool` completo): un valor fuera de rango puede llegar al cálculo si la propia función no lo comprueba. Son herramientas de investigación y docencia; **las escalas clínicas no sustituyen el juicio clínico**.
- **«Verificado» significa que el identificador aparece en lo que devolvieron las bases; no garantiza que la IA haya interpretado bien su contenido.** Hay que leer las fuentes. No es una herramienta de uso clínico.
- La detección de identificadores usa patrones. Un identificador escrito de forma poco habitual puede no detectarse, y una palabra con forma de accesión de UniProt puede tomarse por una.
- Si una base no responde o cambia su API, la herramienta devuelve un error. La IA lo ve y la traza lo muestra.
- NCBI limita a 3 peticiones por segundo sin clave; la app espacia las llamadas.

## Autoría

Fernando Borrás Rocher (Universidad Miguel Hernández de Elche). ORCID: [0000-0002-5519-4573](https://orcid.org/0000-0002-5519-4573)

### Atribución a ToolUniverse

Esta app se basa en **ToolUniverse** (Zitnik Lab, Harvard Medical School; https://github.com/mims-harvard/ToolUniverse), con licencia Apache-2.0. De sus fichas de herramientas (`src/tooluniverse/data/*.json`) reutiliza los nombres de las herramientas y los esquemas de parámetros. En el catálogo ampliado incluye además 144 fichas `BaseRESTTool` (con las descripciones recortadas) en `src/catalogo.js`. El código JavaScript no deriva del código Python de ToolUniverse: es una implementación propia. No es una app oficial de ToolUniverse ni la respalda el Zitnik Lab.

Si usas ToolUniverse en un trabajo, cita también su artículo (véase su repositorio).


### Código de ToolUniverse incluido (Apache-2.0)

Las 80 herramientas de cálculo incorporan el código Python de ToolUniverse (Copyright 2025 ToolUniverse team), bajo la Apache License 2.0. Según su sección 4:

- se incluye una copia de la licencia: [LICENSE-ToolUniverse-Apache-2.0.txt](LICENSE-ToolUniverse-Apache-2.0.txt);
- cada fichero incrustado lleva una cabecera que indica que está modificado, por quién y cuándo;
- **los únicos cambios** son dos líneas de importación por módulo (`from .base_tool import BaseTool` → `from tu_base import BaseTool` y lo mismo con `tool_registry`) y la eliminación de otras importaciones internas del paquete. El cálculo es el código de ToolUniverse, sin tocar.

## Cómo citar

Borrás Rocher, F. (2026). *ToolUniversIA* (v1.0.0) [Software]. (DOI en trámite)

## Licencia

El código propio es MIT: véase [LICENSE](LICENSE). El código Python de ToolUniverse incrustado para las 80 herramientas de cálculo mantiene su Apache License 2.0: véase [LICENSE-ToolUniverse-Apache-2.0.txt](LICENSE-ToolUniverse-Apache-2.0.txt) y el apartado anterior.
