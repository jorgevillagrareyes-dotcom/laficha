---
tags:
  - Psiquiatría
  - Frecuente en sala
  - Urgencia
---

# Intoxicaciones agudas por fármacos y plaguicidas en el adulto

<div class="ficha" markdown>

**Subespecialidad**
Toxicología clínica · Medicina de urgencia · Psiquiatría de enlace

**Guías principales**
Consenso de EE. UU. y Canadá 2023: manejo de la intoxicación por paracetamol (*JAMA Netw Open*) · AHA 2023: paro cardíaco o toxicidad grave por intoxicaciones · AACT/EAPCCT 2005: carbón activado en dosis única

**Otras fuentes**
Revisión del manejo de la intoxicación por organofosforados (Eddleston, *Lancet* 2008) · Centro de Información Toxicológica UC (CITUC) · Ver [intoxicación por sustancias psicoactivas](intoxicacion-por-sustancias-psicoactivas.md), [conducta suicida](conducta-suicida.md), [intoxicaciones en el niño](../pediatria/intoxicaciones-brue-muerte-subita-del-lactante-y-prevencion-de-accidentes.md), [lavado gástrico y carbón activado](../procedimientos/lavado-gastrico-y-carbon.md) e [insuficiencia hepática aguda](../gastroenterologia/hepatitis-aguda-e-insuficiencia-hepatica-aguda.md)

**GES**
No

**Revisado**
Diciembre 2026

</div>

!!! abstract "Resumen en 60 segundos"
    - En el adulto, la mayoría de las intoxicaciones por fármacos son **intencionales**: toda intoxicación voluntaria requiere **evaluación del riesgo suicida** antes del alta.
    - Enfoque: **ABC**, **glicemia capilar**, ECG, **toxíndrome**, descontaminación solo si sirve, **antídoto** cuando existe y llamar al **CITUC (+56 2 2635 3800)**.
    - **Paracetamol**: pide **siempre** un nivel (coingesta silenciosa). Nivel a las **4 horas** en el **nomograma** (línea de **150 µg/mL**); **N-acetilcisteína** si está sobre la línea o si no se puede medir a tiempo; es casi 100 % eficaz en las primeras **8 horas**.
    - **Organofosforados y carbamatos**: toxíndrome **colinérgico** (secreciones, miosis, bradicardia, fasciculaciones). **Atropina** en dosis que se **duplican** hasta **secar los bronquios**; descontaminar la piel y proteger al equipo.
    - **QRS > 100 ms** (tricíclicos y otros bloqueadores de sodio): **bicarbonato de sodio**.
    - **β-bloqueadores y calcioantagonistas**: calcio, **insulina en dosis altas** con glucosa, vasopresores.
    - **Carbón activado** solo si la ingesta es reciente (en general **< 1 hora**), el tóxico se adsorbe y la vía aérea está protegida.

## Definición

Una **intoxicación aguda** es el conjunto de efectos nocivos que produce una sustancia tras una exposición única o en un período breve. Esta página trata los **fármacos** y los **plaguicidas** más relevantes en el adulto; el alcohol y las drogas están en [intoxicación por sustancias psicoactivas](intoxicacion-por-sustancias-psicoactivas.md), y el monóxido de carbono en [intoxicación por CO](../respiratorio/intoxicacion-por-co-ahogamiento-y-cuerpo-extrano.md).

## Epidemiología

### Mundial

- Las intoxicaciones son una causa frecuente de consulta en urgencias y de hospitalización en la UCI.
- La **autointoxicación con plaguicidas** es una de las formas más comunes de suicidio en los países de ingresos bajos y medios.
- El **paracetamol** es la principal causa de **insuficiencia hepática aguda** en EE. UU. y en Europa occidental.

### Chile

!!! chile "Datos nacionales"
    - El **CITUC** (Centro de Información Toxicológica UC) atiende consultas toxicológicas **gratuitas las 24 horas**: **+56 2 2635 3800**. En 2023 recibió **32 731** casos de intoxicación.
    - En los adultos predominan los **medicamentos** (benzodiacepinas, antidepresivos, antipsicóticos, paracetamol, AINE) y, en las zonas agrícolas, los **plaguicidas**.

## Etiología y factores de riesgo

- **Intento suicida** (la causa más frecuente de intoxicación grave en el adulto): antecedente de depresión, intentos previos, consumo de alcohol.
- **Error de dosificación** o polifarmacia en el adulto mayor (digoxina, litio, anticoagulantes).
- **Exposición laboral** a plaguicidas (aplicadores agrícolas, fumigación sin protección).
- **Interacciones** y falla renal o hepática que acumulan el fármaco.

## Fisiopatología

``` mermaid
flowchart TD
    A["Ingesta del tóxico"] --> B["Absorción digestiva<br/>(ventana para el carbón activado)"]
    B --> C["Distribución y metabolismo<br/>(hígado, riñón)"]
    C --> D["Paracetamol: NAPQI agota<br/>el glutatión → necrosis hepática"]
    C --> E["Organofosforados: inhiben la<br/>acetilcolinesterasa → exceso de acetilcolina"]
    C --> F["Tricíclicos: bloqueo de canales<br/>de sodio → QRS ancho, arritmias"]
    G["Antídotos: N-acetilcisteína,<br/>atropina, bicarbonato"] -. "bloquean" .-> D
    G -. "bloquean" .-> E
    G -. "bloquean" .-> F
```

*Figura 1. Mecanismos de tres intoxicaciones frecuentes y dónde actúan sus antídotos. Esquema propio.*

## Clasificación

**Toxíndromes** (orientan cuando no se sabe qué tomó):

| Toxíndrome | Causas | Signos |
|---|---|---|
| **Colinérgico** | **Organofosforados**, carbamatos | **Miosis**, sialorrea, lagrimeo, **broncorrea**, broncoespasmo, **bradicardia**, vómitos, diarrea; **fasciculaciones** y debilidad |
| **Anticolinérgico** | **Tricíclicos**, antihistamínicos, antipsicóticos | **Midriasis**, piel **seca y roja**, hipertermia, **taquicardia**, retención urinaria, delirium |
| **Simpaticomimético** | Cocaína, anfetaminas | Midriasis, **sudoración**, taquicardia, HTA, hipertermia, agitación |
| **Sedante-hipnótico** | Benzodiacepinas, alcohol | Sopor, signos vitales casi normales |
| **Opioide** | Morfina, tramadol, metadona | **Miosis**, **bradipnea**, coma |
| **Serotoninérgico** | ISRS, tramadol, linezolid | **Clonus**, hiperreflexia, temblor, diarrea, hipertermia |

## Clínica

### Paracetamol

- **Dosis tóxica aguda**: **≥ 150 mg/kg** o **≥ 7,5–10 g** en el adulto (menos en alcohólicos crónicos, desnutridos o con inductores enzimáticos).
- **Etapas**:
    1. **0–24 h**: asintomático o náuseas y vómitos. **No te confíes**.
    2. **24–72 h**: alza de las **transaminasas**, dolor en el hipocondrio derecho.
    3. **72–96 h**: **insuficiencia hepática aguda** (ictericia, coagulopatía, encefalopatía, hipoglicemia, acidosis láctica, lesión renal).
    4. **> 4 días**: recuperación completa o muerte.

### Organofosforados y carbamatos

- **Muscarínicos**: secreciones (**broncorrea**, sialorrea, lagrimeo, sudor), **miosis**, **bradicardia**, broncoespasmo, vómitos, diarrea e incontinencia.
- **Nicotínicos**: **fasciculaciones**, debilidad, **parálisis respiratoria**; a veces taquicardia e HTA.
- **Sistema nervioso central**: compromiso de conciencia, convulsiones.
- **Olor** a ajo o a solvente.
- **Síndrome intermedio** (24–96 horas): debilidad proximal, de los pares craneales y **respiratoria**.
- **Neuropatía retardada** (2–3 semanas) con algunos compuestos.
- Los **carbamatos** dan un cuadro parecido, en general más breve.

### Otros fármacos

| Fármaco | Claves clínicas |
|---|---|
| **Antidepresivos tricíclicos** | Anticolinérgico, **QRS ancho**, R alta en aVR, hipotensión, **convulsiones**, arritmias ventriculares |
| **Salicilatos** | Tinnitus, vómitos, **hiperventilación** (alcalosis respiratoria + acidosis metabólica con anión gap alto), fiebre, compromiso de conciencia |
| **β-bloqueadores** | **Bradicardia**, **hipotensión**, hipoglicemia, convulsiones (propranolol) |
| **Calcioantagonistas** | **Hipotensión**, bradicardia (verapamilo, diltiazem), **hiperglicemia** |
| **Digoxina** | Náuseas, vómitos, alteraciones visuales (amarillo), **cualquier arritmia** (TA con bloqueo, bidireccional), **hiperkalemia** en la intoxicación aguda |
| **Metformina** | **Acidosis láctica** grave, sobre todo con falla renal |
| **Metanol y etilenglicol** | Acidosis metabólica con **anión gap alto** y **gap osmolar alto**; ceguera (metanol), falla renal con cristales de oxalato (etilenglicol) |

## Diagnóstico

!!! guia "Evaluación inicial del intoxicado"
    1. **ABC** y signos vitales completos, **temperatura** y **glicemia capilar**.
    2. **Historia** (paciente, familia, ambulancia): **qué**, **cuánto**, **cuándo**, cómo (envases, blísteres, recetas, nota suicida).
    3. **Examen**: pupilas, piel (seca o sudorosa), ruidos intestinales, tono, reflejos y clonus → **toxíndrome**.
    4. **ECG de 12 derivaciones**: QRS, QTc, bradicardia, bloqueos.
    5. **Exámenes** según la sospecha (tabla de laboratorio), con **paracetamol** en toda ingesta voluntaria.
    6. Llamar al **CITUC** si hay dudas sobre la dosis tóxica o el antídoto.

**Nomograma de Rumack-Matthew** (paracetamol, ingesta única de hora conocida):

- Medir el **nivel a las 4 horas** o más tras la ingesta (antes no es interpretable).
- Línea de tratamiento: **150 µg/mL a las 4 horas**, que baja a la mitad cada 4 horas (75 a las 8 h, 37,5 a las 12 h).
- **Sobre la línea** → N-acetilcisteína.
- **No sirve** en las ingestas **repetidas** o escalonadas, ni si no se sabe la hora: en esos casos, tratar si el paracetamol es detectable o las transaminasas están elevadas.

## Laboratorio

| Examen | Para qué |
|---|---|
| **Paracetamol** (nivel) | En **toda** ingesta intencional |
| **Salicilatos** | Si se sospechan o hay acidosis con anión gap alto |
| **Transaminasas, bilirrubina, INR** | Paracetamol, hepatotóxicos |
| **Electrolitos, creatinina, glicemia** | Todos |
| **Gases arteriales, lactato, anión gap** | Acidosis (salicilatos, metformina, alcoholes tóxicos) |
| **Osmolalidad plasmática** (gap osmolar) | Metanol, etilenglicol |
| **Colinesterasa** plasmática o eritrocitaria | Organofosforados (confirma; no debe retrasar la atropina) |
| **Digoxinemia, litemia** | Según la sospecha |
| **CK** | Rabdomiólisis (coma prolongado, convulsiones) |
| **β-hCG** | Mujer en edad fértil |

## Imágenes

- **Radiografía de tórax**: aspiración, edema pulmonar.
- **Radiografía de abdomen**: comprimidos radioopacos (hierro, envases), *body packers*.
- **TC de cerebro**: si hay trauma, focalidad o el compromiso de conciencia no se explica por el tóxico.

## Diagnóstico diferencial

- **Hipoglicemia**, **infección del SNC**, **ACV**, **TEC**, estado epiléptico no convulsivo.
- **Encefalopatías metabólicas** (hepática, urémica, hiponatremia).
- **Hipotermia** o **golpe de calor**.
- Síndrome neuroléptico maligno y síndrome serotoninérgico (ver [trastornos del movimiento por fármacos](../neurologia/trastornos-del-movimiento-por-farmacos.md)).

## Tratamiento

### Medidas generales

1. **Soporte**: vía aérea si Glasgow ≤ 8 o no la protege, oxígeno, volumen, **monitorización**.
2. **Descontaminación digestiva**:
    - **Carbón activado 1 g/kg** (máximo 50 g) **solo** si la ingesta es potencialmente tóxica, de un tóxico que se adsorbe, **reciente** (en general < 1 hora) y con la **vía aérea protegida** (AACT/EAPCCT 2005).
    - **No** sirve en el **litio**, el **hierro**, los **alcoholes** ni los **cáusticos**.
    - El **lavado gástrico** casi nunca está indicado.
3. **Descontaminación cutánea** en los plaguicidas: retirar la ropa y lavar con agua y jabón; el equipo usa **guantes y protección**.
4. **Antídoto** cuando existe.
5. **Eliminación extracorpórea** (hemodiálisis) en casos seleccionados: litio, salicilatos, metanol, etilenglicol, metformina con acidosis grave (criterios EXTRIP).
6. **Evaluación psiquiátrica** de toda intoxicación voluntaria antes del alta (ver [conducta suicida](conducta-suicida.md)).

!!! dosis "Antídotos y tratamientos específicos"
    | Intoxicación | Tratamiento | Comentario |
    |---|---|---|
    | **Paracetamol** | **N-acetilcisteína EV**: **150 mg/kg en 1 h**, luego **50 mg/kg en 4 h** y **100 mg/kg en 16 h** (21 h) | Iniciar si el nivel está **sobre la línea**, si no se tendrá el nivel antes de las **8 horas** o si hay daño hepático. **Prolongar** la última infusión si al final sigue el paracetamol detectable o las transaminasas en alza. Reacciones anafilactoides con el primer bolo: bajar la velocidad, no suspender |
    | **Organofosforados y carbamatos** | **Atropina 1–3 mg EV** en bolo; **duplicar la dosis cada 5 minutos** hasta la **atropinización**, luego infusión | Meta: **bronquios secos** (sin crépitos), FC > 80, PAS > 80 mmHg, axilas secas. **No** usar la midriasis ni la taquicardia como meta. **Oximas** (pralidoxima) en algunos protocolos para los organofosforados; beneficio incierto |
    | **Tricíclicos** (QRS > 100 ms) | **Bicarbonato de sodio 1–2 mEq/kg EV** en bolo; repetir según el QRS y el pH | Convulsiones: **benzodiacepinas**. Evitar el **flumazenil** y la **fisostigmina** |
    | **β-bloqueadores** | **Atropina**, **calcio** (gluconato 3 g o cloruro 1 g EV), **glucagón** 5 mg EV, **insulina en dosis altas** (1 U/kg en bolo + infusión) con **glucosa** y potasio, vasopresores | Marcapaso o soporte mecánico si es refractaria |
    | **Calcioantagonistas** | **Calcio** EV, **insulina en dosis altas** con glucosa, vasopresores | Monitorizar la glicemia y el potasio |
    | **Digoxina** | **Anticuerpos antidigoxina** (Fab) | Indicados en las arritmias graves, **K > 5–5,5** en la intoxicación aguda o compromiso hemodinámico. **No** dar calcio en exceso |
    | **Salicilatos** | **Bicarbonato** EV (alcalinizar la orina), potasio, glucosa | **Hemodiálisis** si hay compromiso neurológico, edema pulmonar, falla renal o niveles muy altos. Cuidado al intubar: mantener la hiperventilación |
    | **Metanol y etilenglicol** | **Fomepizol** (o **etanol** si no hay) + **hemodiálisis** | Además, ácido fólico (metanol) y tiamina con piridoxina (etilenglicol) |
    | **Benzodiacepinas** | **Soporte** | **Flumazenil** solo en casos seleccionados (riesgo de convulsiones en usuarios crónicos o con coingesta proconvulsivante) |
    | **Opioides** | **Naloxona** (ver [sustancias psicoactivas](intoxicacion-por-sustancias-psicoactivas.md)) | — |

## Complicaciones

- **Aspiración** y neumonía.
- **Insuficiencia hepática aguda** (paracetamol) y **lesión renal aguda**.
- **Arritmias** y paro cardíaco.
- **Rabdomiólisis**, síndrome compartimental (coma prolongado).
- **Síndrome intermedio** y neuropatía retardada (organofosforados).
- **Reintento suicida**.

## Pronóstico y seguimiento

- La mayoría de las intoxicaciones se resuelve con **soporte**.
- El **paracetamol** tratado con N-acetilcisteína en las primeras **8 horas** casi nunca causa daño hepático grave; el pronóstico empeora mucho si se trata tarde. Los criterios del **King's College** orientan el trasplante (ver [insuficiencia hepática aguda](../gastroenterologia/hepatitis-aguda-e-insuficiencia-hepatica-aguda.md)).
- Los **organofosforados** ingeridos con intención suicida tienen una mortalidad alta.
- Todo intento suicida requiere **seguimiento en salud mental** y restringir el acceso a los medios (fármacos, plaguicidas).

## Perlas para el internado

!!! perla "Para el turno"
    - **Paracetamol a toda intoxicación voluntaria**, aunque diga que no lo tomó.
    - Si llegan **más de 8 horas** después o no sabes la hora: **inicia la N-acetilcisteína** sin esperar el nivel.
    - **ECG** a todo intoxicado: un **QRS > 100 ms** pide bicarbonato.
    - Organofosforados: la meta de la atropina son los **bronquios secos**, no las pupilas. Protégete de la contaminación.
    - El carbón activado **no** se da al paciente que no protege la vía aérea.
    - Llama al **CITUC (+56 2 2635 3800)**: es gratuito y está las 24 horas.
    - **Nadie se va** tras un intento suicida sin evaluación de salud mental.

## Preguntas de repaso

??? repaso "1. Mujer de 19 años que tomó 30 comprimidos de paracetamol de 500 mg (peso 50 kg) hace 5 horas. Está asintomática. ¿Qué haces?"
    Ingirió **15 g = 300 mg/kg**: dosis potencialmente tóxica. Medir el **nivel de paracetamol** (ya pasaron más de 4 h) y las transaminasas, y llevarlo al **nomograma**; si está sobre la línea, **N-acetilcisteína EV** (150 mg/kg en 1 h, 50 mg/kg en 4 h, 100 mg/kg en 16 h). Si el nivel no estará antes de las 8 horas, **iniciar la NAC** de inmediato. Evaluación por **salud mental** antes del alta.

??? repaso "2. Hombre de 45 años, temporero, con vómitos, sialorrea, crépitos difusos, miosis, FC 48 y fasciculaciones tras fumigar sin protección. ¿Qué tiene y cómo lo tratas?"
    **Intoxicación por organofosforados** (toxíndrome **colinérgico**). Protección del equipo, **retirar la ropa** y lavar la piel, oxígeno, vía aérea si es necesario y **atropina 1–3 mg EV**, **duplicando** la dosis cada 5 minutos hasta **secar los bronquios**, FC > 80 y PAS > 80; luego infusión. Medir la **colinesterasa** y vigilar el **síndrome intermedio**. Notificar la intoxicación por plaguicidas.

??? repaso "3. Mujer de 30 años con depresión, somnolienta, con pupilas dilatadas, piel seca, FC 130 y un ECG con QRS de 130 ms. ¿Qué sospechas y qué haces?"
    **Intoxicación por antidepresivos tricíclicos** (anticolinérgico + bloqueo de sodio). **Bicarbonato de sodio 1–2 mEq/kg EV** en bolo, repetir según el QRS; monitorización, vía aérea si empeora la conciencia y **benzodiacepinas** si convulsiona. **No** usar flumazenil ni fisostigmina.

??? repaso "4. ¿Cuándo das carbón activado?"
    Solo si la ingesta es **potencialmente tóxica**, de un tóxico que **se adsorbe**, **reciente** (en general **< 1 hora**) y con la **vía aérea protegida**. No sirve en el litio, el hierro, los alcoholes ni los cáusticos. El lavado gástrico casi nunca está indicado.

??? repaso "5. Hombre de 70 años, usuario de digoxina y con lesión renal aguda, con náuseas, visión amarilla y bradicardia con bloqueo AV. K 5,8. ¿Qué haces?"
    **Intoxicación digitálica** (crónica, precipitada por la falla renal). Suspender la digoxina, **digoxinemia**, monitorización, corregir el potasio y el magnesio, y **anticuerpos antidigoxina (Fab)** por la arritmia y la hiperkalemia. Evitar el exceso de calcio.

## Referencias

1. Dart RC, Mullins ME, Matoushek T, et al. Management of acetaminophen poisoning in the US and Canada: a consensus statement. *JAMA Netw Open.* 2023;6(8):e2327739. doi:[10.1001/jamanetworkopen.2023.27739](https://doi.org/10.1001/jamanetworkopen.2023.27739)
2. Lavonas EJ, Akpunonu PD, Arens AM, et al. 2023 American Heart Association focused update on the management of patients with cardiac arrest or life-threatening toxicity due to poisoning: an update to the American Heart Association guidelines for cardiopulmonary resuscitation and emergency cardiovascular care. *Circulation.* 2023;148(16). doi:[10.1161/CIR.0000000000001161](https://doi.org/10.1161/CIR.0000000000001161)
3. Chyka PA, Seger D, Krenzelok EP, Vale JA. Position paper: Single-dose activated charcoal. *Clin Toxicol (Phila).* 2005;43(2):61–87. doi:[10.1081/clt-200051867](https://doi.org/10.1081/clt-200051867)
4. Benson BE, Hoppu K, Troutman WG, et al. Position paper update: gastric lavage for gastrointestinal decontamination. *Clin Toxicol (Phila).* 2013;51(3):140–146. doi:[10.3109/15563650.2013.770154](https://doi.org/10.3109/15563650.2013.770154)
5. Eddleston M, Buckley NA, Eyer P, Dawson AH. Management of acute organophosphorus pesticide poisoning. *Lancet.* 2008;371:597–607.
6. Centro de Información Toxicológica de la Pontificia Universidad Católica de Chile (CITUC). Reporte anual abreviado 2023. [cituc.uc.cl](https://cituc.uc.cl/reporte-anual-abreviado-cituc-2023/)
