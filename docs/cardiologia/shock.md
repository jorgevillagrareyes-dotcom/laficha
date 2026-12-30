---
tags:
  - Cardiología
  - Frecuente en sala
  - Urgencia
---

# Shock: enfoque general, cardiogénico, hipovolémico y obstructivo

<div class="ficha" markdown>

**Subespecialidad**
Cardiología · Medicina de urgencia · Paciente crítico

**Guías principales**
Consenso ESICM 2014: shock circulatorio y monitorización hemodinámica · SCAI 2022: clasificación de las etapas del shock (actualización) · ESC 2023: síndromes coronarios agudos (shock cardiogénico)

**Otras fuentes**
Revisión de Vincent y De Backer (*N Engl J Med* 2013) · Surviving Sepsis Campaign 2026 · ATLS 11.ª edición (2025) · AHA/ACC 2026: tromboembolismo pulmonar agudo · Ensayo DanGer Shock (2024)

**EUNACOM**
1.01.2.007 Shock (específico, inicial, derivar) · 4.01.2.031 Shock (cirugía)

**GES**
No como problema propio. Sus causas pueden estar cubiertas (infarto agudo al miocardio, politraumatizado grave)

**Revisado**
Diciembre 2026

</div>

!!! abstract "Resumen en 60 segundos"
    - **Shock** = falla circulatoria aguda con **hipoperfusión tisular**: el aporte de oxígeno no alcanza para lo que necesitan las células. La **hipotensión** (PAS < 90 o PAM < 65 mmHg) es frecuente, pero **no es obligatoria**.
    - Se reconoce por las **tres ventanas de la perfusión**: **piel** (fría, moteada, llene capilar lento), **riñón** (diuresis < 0,5 mL/kg/h) y **cerebro** (confusión), más un **lactato > 2 mmol/L**.
    - Cuatro tipos: **distributivo** (el más frecuente; sobre todo séptico), **cardiogénico**, **hipovolémico** y **obstructivo** (TEP masivo, taponamiento, neumotórax a tensión).
    - La **ecografía al lado de la cama** (corazón, vena cava, pulmón, abdomen) orienta el tipo en minutos.
    - Tratamiento: **VIP** (ventilar, infundir, bombear) y **tratar la causa**. Meta inicial **PAM ≥ 65 mmHg**; **noradrenalina** como vasopresor de primera línea en casi todos.
    - **Hipovolémico hemorrágico**: detener el sangrado, **sangre** antes que cristaloides, **ácido tranexámico** en el trauma, hipotensión permisiva si no hay TEC.
    - **Cardiogénico**: **revascularizar** la arteria culpable en el infarto; **dobutamina** si hay bajo gasto; no más volumen si hay congestión.

## Definición

El **shock** es una **falla circulatoria aguda y generalizada** que causa un desequilibrio entre el **aporte** y el **consumo de oxígeno** de los tejidos. El resultado es **hipoxia celular**, metabolismo anaeróbico (**lactato**) y, si no se corrige, **falla orgánica múltiple** y muerte (consenso ESICM 2014).

- La **hipotensión** (PAS < 90 mmHg, PAM < 65 mmHg o caída > 40 mmHg de la basal) es lo habitual, pero puede haber **shock con presión normal** al inicio (compensado por la vasoconstricción y la taquicardia).
- **Lactato > 2 mmol/L** apoya la hipoperfusión; su descenso con el tratamiento indica respuesta.

## Epidemiología

### Mundial

- Afecta a cerca de **un tercio** de los pacientes de una UCI (Vincent y De Backer, 2013).
- En una gran serie de pacientes con shock tratados en la UCI: **séptico ~ 62 %**, **cardiogénico ~ 16 %**, **hipovolémico ~ 16 %**, otros distributivos ~ 4 % y **obstructivo ~ 2 %**.
- La mortalidad del **shock séptico** es de **~ 30–40 %**, y la del **shock cardiogénico** por infarto, de **~ 40–50 %** pese a la revascularización.

### Chile

!!! chile "Datos nacionales"
    - No hay un registro nacional de shock. Sus causas principales son las mismas que en el mundo: **sepsis** (neumonía, infección urinaria, abdomen), **infarto** y **trauma**.
    - El **infarto agudo al miocardio** y el **politraumatizado grave** son problemas **GES**, lo que garantiza el acceso a la revascularización y al manejo del trauma.

## Etiología y factores de riesgo

| Tipo | Mecanismo | Causas |
|---|---|---|
| **Distributivo** | Vasodilatación y mala distribución del flujo | **Sepsis** (la principal), **anafilaxia**, **neurogénico** (lesión medular sobre T6), insuficiencia suprarrenal, intoxicaciones |
| **Cardiogénico** | Falla de la bomba | **Infarto** (sobre todo con falla del VI), complicaciones mecánicas (rotura del septum o del músculo papilar), miocarditis, arritmias, valvulopatías agudas, IC crónica descompensada |
| **Hipovolémico** | Pérdida del volumen circulante | **Hemorragia** (trauma, hemorragia digestiva, rotura de aneurisma, embarazo ectópico) y pérdidas no hemorrágicas (diarrea, vómitos, quemaduras, poliuria, tercer espacio en la pancreatitis) |
| **Obstructivo** | Obstáculo al llene o al vaciamiento del corazón | **TEP masivo**, **taponamiento cardíaco**, **neumotórax a tensión**, disección aórtica con compromiso cardíaco |

Un mismo paciente puede tener **más de un tipo** (por ejemplo, séptico con depresión miocárdica, o hipovolémico y distributivo en la pancreatitis).

## Fisiopatología

El **aporte de oxígeno** (DO₂) depende del **gasto cardíaco** (frecuencia cardíaca × volumen sistólico) y del **contenido arterial de oxígeno** (hemoglobina y saturación). La **presión arterial** depende del gasto cardíaco y de la **resistencia vascular sistémica**.

``` mermaid
flowchart TD
    A["Caída del gasto cardíaco<br/>(hipovolémico, cardiogénico, obstructivo)<br/>o de la resistencia vascular (distributivo)"] --> B["Hipotensión e hipoperfusión"]
    B --> C["Compensación: simpático,<br/>taquicardia, vasoconstricción,<br/>renina-angiotensina, ADH"]
    C --> D["Shock compensado:<br/>PA casi normal, piel fría,<br/>oliguria, lactato en ascenso"]
    D -->|"Sin tratamiento"| E["Hipoxia celular:<br/>metabolismo anaeróbico,<br/>lactato, acidosis"]
    E --> F["Disfunción endotelial,<br/>inflamación, coagulopatía"]
    F --> G["Falla orgánica múltiple<br/>y muerte"]
```

*Figura 1. Del insulto inicial a la falla orgánica. Esquema propio basado en Vincent y De Backer (2013) y el consenso ESICM 2014.*

**Perfil hemodinámico de cada tipo**

| Tipo | Gasto cardíaco | Resistencia vascular | Presiones de llene (PVC) | Piel |
|---|---|---|---|---|
| **Distributivo** | **Alto** o normal (tras el volumen) | **Baja** | Baja o normal | **Caliente** al inicio |
| **Cardiogénico** | **Bajo** | Alta | **Alta** (congestión) | Fría |
| **Hipovolémico** | **Bajo** | Alta | **Baja** | Fría, pálida |
| **Obstructivo** | **Bajo** | Alta | **Alta** (yugulares ingurgitadas) | Fría |

## Clasificación

- **Por mecanismo**: distributivo, cardiogénico, hipovolémico y obstructivo (tabla de etiología).
- **Shock hemorrágico (ATLS)**: clases **I a IV** según la pérdida estimada (< 15 %, 15–30 %, 31–40 %, > 40 % de la volemia). La taquicardia, el descenso de la PA y la confusión aparecen en forma progresiva; la **hipotensión** aparece en las clases III y IV.
- **Shock cardiogénico (SCAI 2022)**: cinco etapas que ordenan la gravedad y el pronóstico.

| Etapa SCAI | Descripción |
|---|---|
| **A** (*at risk*) | En riesgo, sin signos de shock (por ejemplo, infarto extenso) |
| **B** (*beginning*) | Hipotensión o taquicardia relativas, **sin hipoperfusión** |
| **C** (*classic*) | **Hipoperfusión** que requiere una intervención (inótropo, vasopresor, soporte mecánico o volumen) |
| **D** (*deteriorating*) | Empeora o no responde al tratamiento inicial |
| **E** (*extremis*) | Colapso circulatorio, paro cardiorrespiratorio refractario o soporte mecánico máximo |

## Clínica

!!! alarma "Signos de hipoperfusión: las tres ventanas"
    - **Piel**: fría, sudorosa, **moteada** (rodillas), **llene capilar > 3 segundos**.
    - **Riñón**: **diuresis < 0,5 mL/kg/h**.
    - **Cerebro**: ansiedad, **confusión**, somnolencia.
    - Además: **taquicardia**, taquipnea, **hipotensión** y **lactato > 2 mmol/L**.

Pistas del tipo de shock:

- **Séptico**: fiebre o hipotermia, foco infeccioso, piel caliente al inicio. Ver [sepsis y shock séptico](../infectologia/sepsis-y-shock-septico.md).
- **Anafiláctico**: exposición reciente (fármaco, alimento, picadura), urticaria, angioedema, broncoespasmo. Ver [anafilaxia](../reumatologia/anafilaxia.md).
- **Neurogénico**: trauma raquimedular alto con **hipotensión y bradicardia**, piel caliente y seca bajo la lesión.
- **Cardiogénico**: dolor torácico, **crépitos**, **ingurgitación yugular**, tercer ruido, soplo nuevo (complicación mecánica), arritmia.
- **Hipovolémico**: sangrado visible u oculto (melena, distensión abdominal, fractura de pelvis o fémur), yugulares planas, mucosas secas.
- **Obstructivo**:
    - **Taponamiento**: **tríada de Beck** (hipotensión, ingurgitación yugular, ruidos apagados) y **pulso paradójico**.
    - **Neumotórax a tensión**: dificultad respiratoria, **murmullo abolido**, timpanismo, desviación de la tráquea.
    - **TEP masivo**: disnea súbita, hipoxemia, factores de riesgo de TVP, falla del VD.

## Diagnóstico

El diagnóstico del shock es **clínico** (hipoperfusión ± hipotensión) y se apoya en el **lactato**. Lo urgente es **identificar el tipo** y la **causa** mientras se reanima.

``` mermaid
flowchart TD
    A["Hipoperfusión ± hipotensión<br/>+ lactato"] --> B["Reanimar (VIP) y monitorizar"]
    B --> C["Ecografía al lado de la cama"]
    C --> D{"¿Corazón?"}
    D -->|"Derrame con colapso<br/>de cavidades derechas"| E["Taponamiento:<br/>pericardiocentesis"]
    D -->|"VD dilatado,<br/>VI pequeño"| F["TEP masivo:<br/>trombólisis"]
    D -->|"VI hipocontráctil,<br/>líneas B"| G["Cardiogénico"]
    D -->|"Corazón hiperdinámico"| H{"¿Vena cava?"}
    H -->|"Pequeña y colapsable"| I["Hipovolémico o distributivo:<br/>buscar sangrado o foco"]
    C --> J["Pulmón sin deslizamiento<br/>pleural: neumotórax"]
```

*Figura 2. Orientación del tipo de shock con ecografía al lado de la cama. Esquema propio basado en el consenso ESICM 2014. Ver [POCUS](../procedimientos/pocus.md).*

- **Monitorización**: PA (invasiva si usa vasopresores), ECG continuo, saturación, **diuresis horaria** (sonda Foley), lactato seriado.
- **Respuesta a volumen**: elevación pasiva de las piernas o mini bolo de 250 mL con medición del gasto (consenso ESICM 2014); evitar guiarse solo por la PVC.

## Laboratorio

| Examen | Para qué |
|---|---|
| **Lactato** | Gravedad y respuesta; repetir a las **2–4 horas** |
| **Gases arteriales** | Acidosis metabólica, oxigenación |
| **Hemograma** | Anemia (sangrado), leucocitosis, plaquetas |
| **Grupo y Rh, pruebas cruzadas** | Ante sangrado |
| **Creatinina, electrolitos, perfil hepático** | Daño de órganos |
| **Pruebas de coagulación, fibrinógeno** | Coagulopatía (trauma, CID) |
| **Troponina, ECG** | Infarto (cardiogénico) |
| **Hemocultivos y cultivos** | Sospecha de sepsis (antes del antibiótico si no lo retrasa) |
| **Dímero D, BNP** | Según la sospecha (TEP, falla cardíaca) |
| **β-hCG** | Mujer en edad fértil (embarazo ectópico) |
| **Cortisol** | Sospecha de insuficiencia suprarrenal |

## Imágenes

- **Ecografía al lado de la cama** (corazón, vena cava inferior, pulmón, abdomen con protocolo FAST en el trauma, aorta): primera elección en la sala de reanimación.
- **Radiografía de tórax**: congestión, neumotórax, neumonía.
- **Ecocardiograma formal**: función ventricular, valvulopatías, complicaciones mecánicas del infarto.
- **Angio-TC**: TEP, disección aórtica, sangrado activo; **solo si el paciente está estable** para el traslado.

## Diagnóstico diferencial

- **Hipotensión sin hipoperfusión**: efecto de fármacos (antihipertensivos, sedantes), hipotensión ortostática, crónica en la cirrosis o la IC avanzada.
- **Lactato alto sin shock**: convulsiones, ejercicio intenso, **metformina**, insuficiencia hepática, β-agonistas, déficit de tiamina.
- Dentro del shock, buscar siempre las causas **reversibles de inmediato**: neumotórax a tensión, taponamiento, TEP masivo, anafilaxia, hipoglicemia, insuficiencia suprarrenal.

## Tratamiento

### Principios generales (todos los tipos)

!!! guia "VIP: ventilar, infundir y bombear"
    - **V**: oxígeno para una saturación de **92–96 %**; intubación si hay falla respiratoria o compromiso de conciencia (cuidado con la inducción: puede precipitar un paro).
    - **I**: **dos vías venosas gruesas**; **cristaloides balanceados** en bolos de **250–500 mL** con reevaluación tras cada bolo. En el shock séptico, **≥ 30 mL/kg** en las primeras 3 horas si hay hipoperfusión (SSC 2026). **Sangre** en el hemorrágico.
    - **P**: **noradrenalina** si la hipotensión persiste pese al volumen o mientras se infunde, para una **PAM ≥ 65 mmHg**. Puede partir por una **vía periférica** gruesa y proximal por poco tiempo, vigilando la extravasación. Luego, catéter venoso central y línea arterial.
    - **Tratar la causa** a la vez: antibiótico y control del foco, revascularización, control del sangrado, descompresión, pericardiocentesis, trombólisis.
    - **Metas**: PAM ≥ 65 mmHg, diuresis > 0,5 mL/kg/h, **lactato en descenso**, llene capilar normal, mejoría del estado mental.

!!! dosis "Fármacos vasoactivos más usados"
    | Fármaco | Dosis habitual | Uso |
    |---|---|---|
    | **Noradrenalina** | **0,05–0,5 µg/kg/min** (o 2–20 µg/min) | **Primera línea** en el shock séptico, cardiogénico con hipotensión y casi todos los demás |
    | **Vasopresina** | **0,03 U/min** (dosis fija) | Segundo vasopresor en el séptico (ahorra noradrenalina) |
    | **Adrenalina** | **0,05–0,5 µg/kg/min** | Anafilaxia refractaria; tercer fármaco en el séptico; bajo gasto refractario |
    | **Dobutamina** | **2,5–10 µg/kg/min** | Inótropo en el **bajo gasto** (cardiogénico) cuando la PA lo permite |
    | **Fenilefrina** | 0,5–2 µg/kg/min | Alternativa si hay taquiarritmias; puede bajar el gasto |

    La **dopamina** ya no se recomienda como primera línea: produce más arritmias que la noradrenalina.

### Shock hipovolémico hemorrágico

- **Detener el sangrado**: compresión directa, torniquete, cinturón pélvico, cirugía o embolización, endoscopía en la hemorragia digestiva.
- **Reposición**: **glóbulos rojos, plasma y plaquetas** en proporción equilibrada (protocolo de transfusión masiva) en vez de grandes volúmenes de cristaloides. Ver [transfusión de hemocomponentes](../indicaciones/transfusion.md).
- **Ácido tranexámico 1 g EV** en 10 minutos, dentro de las **3 horas** del trauma, seguido de **1 g en 8 horas**.
- **Hipotensión permisiva** (PAS **80–90 mmHg**) hasta controlar el sangrado, **salvo en el TEC**, donde se busca una PAM ≥ 80 mmHg.
- Evitar la **tríada letal**: hipotermia, acidosis y coagulopatía (calentar fluidos y paciente, calcio EV si hay hipocalcemia).
- Ver [trauma y politraumatizado](../cirugia/trauma-y-shock/trauma-y-politraumatizado.md) y [hemorragia digestiva alta](../gastroenterologia/hemorragia-digestiva-alta.md).

### Shock cardiogénico

- **Infarto con shock**: **angioplastía primaria** de la arteria culpable lo antes posible (ESC 2023); revascularizar solo la culpable en el procedimiento inicial (ensayo CULPRIT-SHOCK). Trasladar a un centro con hemodinamia.
- **Fármacos**: **noradrenalina** si hay hipotensión; **dobutamina** si hay bajo gasto con PA aceptable.
- **Volumen**: solo un bolo pequeño si no hay congestión (sospecha de infarto del **VD**: el VD necesita precarga; evitar nitratos y diuréticos).
- **Soporte mecánico** en centros especializados: el **balón de contrapulsación no se usa de rutina**; el ensayo **DanGer Shock** (2024) mostró menos mortalidad con una microbomba axial en el infarto con elevación del ST y shock, a costa de más complicaciones.
- **Arritmias**: cardioversión eléctrica si son la causa. Ver [paro cardiorrespiratorio y arritmias](paro-cardiorrespiratorio-y-arritmias.md).
- **Complicaciones mecánicas** (soplo nuevo): ecocardiograma urgente y cirugía.

### Shock obstructivo

- **Neumotórax a tensión**: **descompresión inmediata** con aguja (sin esperar la radiografía) y luego drenaje pleural. Ver [descompresión con aguja](../procedimientos/descompresion-aguja.md).
- **Taponamiento**: volumen y **pericardiocentesis** urgente (o ventana pericárdica). Ver [pericarditis y taponamiento](pericarditis-y-taponamiento.md).
- **TEP de alto riesgo**: anticoagulación con heparina no fraccionada y **trombólisis sistémica** (o trombectomía si está contraindicada). Ver [tromboembolismo pulmonar](../respiratorio/tromboembolismo-pulmonar.md).

### Shock distributivo

- **Séptico**: antibiótico en **< 1 hora**, control del foco, cristaloides, noradrenalina; **hidrocortisona 200 mg/día** si necesita vasopresores en forma sostenida. Ver [sepsis y shock séptico](../infectologia/sepsis-y-shock-septico.md).
- **Anafiláctico**: **adrenalina IM 0,5 mg** (adulto) y volumen. Ver [anafilaxia](../reumatologia/anafilaxia.md).
- **Neurogénico**: volumen y vasopresor (noradrenalina); **atropina** si hay bradicardia sintomática.
- **Suprarrenal**: **hidrocortisona 100 mg EV** sin esperar el cortisol. Ver [insuficiencia suprarrenal](../endocrinologia/insuficiencia-suprarrenal.md).

## Complicaciones

- **Lesión renal aguda**, **SDRA**, **daño hepático isquémico**, isquemia mesentérica, **CID**.
- **Falla orgánica múltiple**: la principal causa de muerte.
- De los vasopresores: arritmias, isquemia digital o mesentérica, **necrosis por extravasación**.
- Del volumen excesivo: **edema pulmonar**, síndrome compartimental abdominal.

## Pronóstico y seguimiento

- El pronóstico depende de la **causa**, del **tiempo hasta el tratamiento** y del número de órganos que fallan.
- Un **lactato que no baja** a las 2–6 horas y la necesidad de **dosis altas de vasopresores** marcan mal pronóstico.
- Todo paciente con shock va a una **unidad de paciente crítico**.

## Perlas para el internado

!!! perla "Para el turno"
    - La **PA normal no descarta el shock**: mira la piel, la diuresis, la conciencia y el lactato.
    - **Yugulares**: ingurgitadas = cardiogénico u obstructivo; planas = hipovolémico o distributivo.
    - Antes de seguir con volumen, **descarta las causas que se resuelven con las manos**: neumotórax a tensión, taponamiento, TEP masivo, anafilaxia.
    - Pide la **ecografía** temprano: en 5 minutos te dice mucho del tipo de shock.
    - La **noradrenalina** puede partir por una vía periférica gruesa mientras se instala el catéter central.
    - En el trauma, **sangre antes que suero** y **ácido tranexámico** dentro de las 3 horas.
    - **Hidrocortisona** si no responde y hay sospecha de insuficiencia suprarrenal (uso crónico de corticoides).

## Preguntas de repaso

??? repaso "1. Hombre de 68 años con dolor torácico de 3 horas. PA 78/50, FC 112, crépitos en ambos campos, yugulares ingurgitadas, piel fría. ECG con supradesnivel del ST de V1 a V5. ¿Qué tipo de shock tiene y cuál es el manejo?"
    **Shock cardiogénico** por un infarto anterior extenso (gasto bajo con congestión). Oxígeno si satura < 90 %, **noradrenalina** para la PAM ≥ 65, **no** dar más volumen (congestión), aspirina y anticoagulación, y **angioplastía primaria urgente** de la arteria culpable en un centro con hemodinamia. Dobutamina si persiste el bajo gasto. Etapa SCAI C.

??? repaso "2. Mujer de 25 años, chocada en moto. PA 82/50, FC 130, confusa, abdomen distendido, FAST positivo. ¿Qué haces?"
    **Shock hipovolémico hemorrágico** (clase III–IV). Dos vías gruesas, **activar la transfusión masiva** (glóbulos rojos, plasma y plaquetas), **ácido tranexámico 1 g EV** (dentro de las 3 horas), hipotensión permisiva (PAS 80–90, no tiene TEC evidente), calentar y **laparotomía urgente** para el control del sangrado.

??? repaso "3. Hombre de 55 años intubado en la UCI que de pronto se pone hipotenso, con presiones de vía aérea altas, saturación 80 % y murmullo abolido a derecha. ¿Qué haces primero?"
    **Neumotórax a tensión** (shock obstructivo). **Descompresión inmediata con aguja** en el 4.º o 5.º espacio intercostal en la línea axilar media (o el 2.º espacio en la línea medioclavicular), sin esperar la radiografía, y luego **drenaje pleural**.

??? repaso "4. ¿Cómo distingues en la cama un shock hipovolémico de uno cardiogénico?"
    Ambos tienen **gasto bajo** y piel fría. En el **cardiogénico** hay **congestión**: yugulares ingurgitadas, crépitos, tercer ruido y, en la ecografía, un VI hipocontráctil con líneas B. En el **hipovolémico**, las yugulares están planas, el pulmón seco, el corazón hiperdinámico y la vena cava pequeña y colapsable.

??? repaso "5. Paciente con shock séptico que sigue con PAM de 58 pese a 30 mL/kg de cristaloides. ¿Qué vasopresor indicas y cuál es la meta?"
    **Noradrenalina** (primera línea) para una **PAM ≥ 65 mmHg**. Si necesita dosis crecientes, agregar **vasopresina 0,03 U/min** y considerar **hidrocortisona 200 mg/día**. Monitorizar con línea arterial, diuresis horaria y lactato seriado.

## Referencias

1. Vincent JL, De Backer D. Circulatory shock. *N Engl J Med.* 2013;369:1726–1734.
2. Cecconi M, De Backer D, Antonelli M, et al. Consensus on circulatory shock and hemodynamic monitoring. Task force of the European Society of Intensive Care Medicine. *Intensive Care Med.* 2014;40:1795–1815. doi:[10.1007/s00134-014-3525-z](https://doi.org/10.1007/s00134-014-3525-z)
3. Naidu SS, Baran DA, Jentzer JC, et al. SCAI SHOCK Stage Classification Expert Consensus Update: A Review and Incorporation of Validation Studies. *J Am Coll Cardiol.* 2022. [PubMed](https://pubmed.ncbi.nlm.nih.gov/35115207/)
4. Byrne RA, et al. 2023 ESC Guidelines for the management of acute coronary syndromes. *Eur Heart J.* 2023;44:3720–3826.
5. Prescott HC, Antonelli M, Alhazzani W, et al. Surviving Sepsis Campaign: International Guidelines for Management of Sepsis and Septic Shock 2026. *Crit Care Med.* 2026;54:725–812. [PubMed](https://pubmed.ncbi.nlm.nih.gov/41869847/)
6. American College of Surgeons, Committee on Trauma. *Advanced Trauma Life Support (ATLS).* 11.ª ed. Chicago: ACS; 2025. [facs.org](https://www.facs.org/for-medical-professionals/news-publications/news-and-articles/acs-brief/september-16-2025-issue/trauma-care-gets-major-upgrade-with-launch-of-atls-11/)
7. Rossaint R, Afshari A, Bouillon B, et al. The European guideline on management of major bleeding and coagulopathy following trauma: sixth edition. *Crit Care.* 2023;27(1):80. doi:[10.1186/s13054-023-04327-7](https://doi.org/10.1186/s13054-023-04327-7)
8. Creager MA, et al. 2026 AHA/ACC/ACCP/ACEP/CHEST/SCAI/SHM/SIR/SVM/SVN Guideline for the Evaluation and Management of Acute Pulmonary Embolism in Adults. *Circulation.* 2026;153(12):e977–e1051. doi:[10.1161/CIR.0000000000001415](https://doi.org/10.1161/CIR.0000000000001415)
9. Møller JE, Engstrøm T, Jensen LO, et al. Microaxial Flow Pump or Standard Care in Infarct-Related Cardiogenic Shock (DanGer Shock). *N Engl J Med.* 2024;390:1382–1393.
