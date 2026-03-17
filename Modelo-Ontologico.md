<html>
<body>
<!--StartFragment--><h2 data-section-id="mvhltu" data-start="142" data-end="162">Modelo ontológico</h2>
<h3 data-section-id="lxn2ji" data-start="164" data-end="185">1. Ontología base</h3>
<p data-start="187" data-end="313">La aplicación OSDi se basa en la ontología <strong data-start="230" data-end="241">StaDiOS</strong> (<em data-start="243" data-end="298">Standard Description of Diseases for Ontology Studies</em>), cuya IRI es:</p>
<pre class="overflow-visible! px-0!" data-start="315" data-end="382"><div class="relative w-full mt-4 mb-1"><div class=""><div class="relative"><div class="h-full min-h-0 min-w-0"><div class="h-full min-h-0 min-w-0"><div class="border border-token-border-light border-radius-3xl corner-superellipse/1.1 rounded-3xl"><div class="h-full w-full border-radius-3xl bg-token-bg-elevated-secondary corner-superellipse/1.1 overflow-clip rounded-3xl lxnfua_clipPathFallback"><div class="pointer-events-none absolute end-1.5 top-1 z-2 md:end-2 md:top-1"></div><div class="pe-11 pt-3"><div class="relative z-0 flex max-w-full"><div id="code-block-viewer" dir="ltr" class="q9tKkq_viewer cm-editor z-10 light:cm-light dark:cm-light flex h-full w-full flex-col items-stretch ͼk ͼy"><div class="cm-scroller"><div class="cm-content q9tKkq_readonly"><span>http://www.semanticweb.org/storh/ontologies/2022/11/StaDiOS</span></div></div></div></div></div></div></div></div></div><div class=""><div class=""></div></div></div></div></div></pre>
<p data-start="384" data-end="445">El archivo de la ontología en formato <code data-start="422" data-end="428">.owl</code> se encuentra en:</p>
<pre class="overflow-visible! px-0!" data-start="447" data-end="482"><div class="relative w-full mt-4 mb-1"><div class=""><div class="relative"><div class="h-full min-h-0 min-w-0"><div class="h-full min-h-0 min-w-0"><div class="border border-token-border-light border-radius-3xl corner-superellipse/1.1 rounded-3xl"><div class="h-full w-full border-radius-3xl bg-token-bg-elevated-secondary corner-superellipse/1.1 overflow-clip rounded-3xl lxnfua_clipPathFallback"><div class="pointer-events-none absolute end-1.5 top-1 z-2 md:end-2 md:top-1"></div><div class="pe-11 pt-3"><div class="relative z-0 flex max-w-full"><div id="code-block-viewer" dir="ltr" class="q9tKkq_viewer cm-editor z-10 light:cm-light dark:cm-light flex h-full w-full flex-col items-stretch ͼk ͼy"><div class="cm-scroller"><div class="cm-content q9tKkq_readonly"><span>frontend/public/StaDiOS.owl</span></div></div></div></div></div></div></div></div></div><div class=""><div class=""></div></div></div></div></div></pre>
<p data-start="484" data-end="645">StaDiOS proporciona la estructura semántica necesaria para modelar enfermedades, su progresión, las intervenciones y los parámetros asociados dentro del sistema.</p>
<hr data-start="647" data-end="650">
<h3 data-section-id="1ev75lh" data-start="652" data-end="677">2. Clases principales</h3>
<p data-start="679" data-end="750">Las clases de la ontología se organizan en distintos módulos temáticos:</p>
<div class="TyagGW_tableContainer"><div tabindex="-1" class="group TyagGW_tableWrapper flex flex-col-reverse w-fit">
Módulo | Clases
-- | --
Enfermedad | Disease, InheritedDisease, RareDisease, InfectiousDisease
Progresión clínica | Manifestation (ACUTE/CHRONIC), Development (NATURAL/MODIFIED)
Reglas de combinación | CoexistentDiseaseProgressionSet, AlternativeDiseaseProgressionSet, SequentialDiseaseProgressionSet
Intervenciones | Intervention, TreatmentStrategy, DetectionStrategy, FollowUpStrategy
Población | Population, EpidemiologicalParameter, Attribute
Parámetros | DeterministicParameter, SecondOrderUncertaintyParameter, ModifierParameter
Distribuciones | NormalDistributionExpression, UniformDistributionExpression, BetaDistributionExpression, GammaDistributionExpression
Economía | Cost, Utility

</div></div>
<hr data-start="1527" data-end="1530">
<h3 data-section-id="6gx9eo" data-start="1532" data-end="1556">3. Propiedades clave</h3>
<p data-start="1558" data-end="1645">Las propiedades permiten establecer relaciones entre entidades y definir sus atributos.</p>
<p data-start="1647" data-end="1684"><strong data-start="1647" data-end="1684">Object properties más relevantes:</strong></p>
<ul data-start="1686" data-end="1865">
<li data-section-id="3ormqm" data-start="1686" data-end="1712">
<p data-start="1688" data-end="1712">hasDiseaseDevelopments</p>
</li>
<li data-section-id="mcq134" data-start="1713" data-end="1745">
<p data-start="1715" data-end="1745">hasDevelopmentManifestations</p>
</li>
<li data-section-id="1gmi8gb" data-start="1746" data-end="1770">
<p data-start="1748" data-end="1770">hasManifestationCost</p>
</li>
<li data-section-id="14jk3aq" data-start="1771" data-end="1785">
<p data-start="1773" data-end="1785">hasUtility</p>
</li>
<li data-section-id="1rcwfce" data-start="1786" data-end="1817">
<p data-start="1788" data-end="1817">hasEpidemiologicalParameter</p>
</li>
<li data-section-id="nykslx" data-start="1818" data-end="1852">
<p data-start="1820" data-end="1852">hasUncertaintyCharacterization</p>
</li>
<li data-section-id="1k6qzpa" data-start="1853" data-end="1865">
<p data-start="1855" data-end="1865">modifies</p>
</li>
</ul>
<p data-start="1867" data-end="1906"><strong data-start="1867" data-end="1906">Datatype properties más relevantes:</strong></p>
<ul data-start="1908" data-end="2043">
<li data-section-id="fts984" data-start="1908" data-end="1926">
<p data-start="1910" data-end="1926">hasDescription</p>
</li>
<li data-section-id="jsoixz" data-start="1927" data-end="1947">
<p data-start="1929" data-end="1947">hasExpectedValue</p>
</li>
<li data-section-id="p5ri0v" data-start="1948" data-end="1966">
<p data-start="1950" data-end="1966">hasProbability</p>
</li>
<li data-section-id="db1cmk" data-start="1967" data-end="1982">
<p data-start="1969" data-end="1982">hasDuration</p>
</li>
<li data-section-id="xgzyya" data-start="1983" data-end="1998">
<p data-start="1985" data-end="1998">hasOnSetAge</p>
</li>
<li data-section-id="1ohq13u" data-start="1999" data-end="2013">
<p data-start="2001" data-end="2013">hasCountry</p>
</li>
<li data-section-id="1t774ym" data-start="2014" data-end="2027">
<p data-start="2016" data-end="2027">hasAmount</p>
</li>
<li data-section-id="texx9x" data-start="2028" data-end="2043">
<p data-start="2030" data-end="2043">hasCurrency</p>
</li>
</ul>
<hr data-start="2045" data-end="2048">
<h3 data-section-id="1iu0zrc" data-start="2050" data-end="2077">4. Patrones ontológicos</h3>
<p data-start="2079" data-end="2163">El modelo sigue varios patrones ontológicos clave que estructuran su comportamiento:</p>
<ul data-start="2165" data-end="2813">
<li data-section-id="18101br" data-start="2165" data-end="2305">
<p data-start="2167" data-end="2305"><strong data-start="2167" data-end="2187">Strategy Pattern</strong><br data-start="2187" data-end="2190">
Las intervenciones se modelan mediante una estrategia compuesta por pasos (<em data-start="2267" data-end="2278">Treatment</em>, <em data-start="2280" data-end="2291">Detection</em>, <em data-start="2293" data-end="2303">FollowUp</em>).</p>
</li>
<li data-section-id="1sskrbv" data-start="2307" data-end="2510">
<p data-start="2309" data-end="2510"><strong data-start="2309" data-end="2333">Modification Pattern</strong><br data-start="2333" data-end="2336">
Las intervenciones pueden modificar parámetros de manifestaciones o desarrollos mediante entidades intermedias como <em data-start="2454" data-end="2481">ManifestationModification</em> o <em data-start="2484" data-end="2509">DevelopmentModification</em>.</p>
</li>
<li data-section-id="13u8vo3" data-start="2512" data-end="2688">
<p data-start="2514" data-end="2688"><strong data-start="2514" data-end="2537">Uncertainty Pattern</strong><br data-start="2537" data-end="2540">
Un parámetro puede ser determinista o estocástico. En este último caso, se asocia a una distribución representada como un individuo independiente.</p>
</li>
<li data-section-id="1sez5ab" data-start="2690" data-end="2813">
<p data-start="2692" data-end="2813"><strong data-start="2692" data-end="2715">Progression Pattern</strong><br data-start="2715" data-end="2718">
Las manifestaciones se agrupan mediante reglas de tipo coexistente, alternativa o secuencial.</p>
</li>
</ul>
<hr data-start="2815" data-end="2818">
<h3 data-section-id="1cwx20o" data-start="2820" data-end="2853">5. Estructura de un individuo</h3>
<p data-start="2855" data-end="2906">Los individuos en la ontología se definen mediante:</p>
<ul data-start="2908" data-end="3078">
<li data-section-id="144lebj" data-start="2908" data-end="2925">
<p data-start="2910" data-end="2925">Una IRI única</p>
</li>
<li data-section-id="1mu98a0" data-start="2926" data-end="2959">
<p data-start="2928" data-end="2959">Una o varias clases asociadas</p>
</li>
<li data-section-id="1sym5sm" data-start="2960" data-end="3025">
<p data-start="2962" data-end="3025">Propiedades de objeto que los relacionan con otros individuos</p>
</li>
<li data-section-id="hy3d1g" data-start="3026" data-end="3078">
<p data-start="3028" data-end="3078">Propiedades de datos que describen sus atributos</p>
</li>
</ul>
<p data-start="3080" data-end="3236">Por ejemplo, un parámetro epidemiológico puede representarse como un individuo asociado a una distribución Beta, modelando así la incertidumbre de su valor.</p><!--EndFragment-->
</body>
</html>