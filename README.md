# Toyota.col
<!DOCTYPE html>
<html lang="es">
<head>
    <meta charset="UTF-8">
    <meta name="viewport" content="width=device-width, initial-scale=1.0">
    <title>Toyota | Identidad, Deporte y Presencia Global</title>
    <script src="https://cdn.tailwindcss.com"></script>
    <link href="https://fonts.googleapis.com/css2?family=Inter:wght@300;400;600;700;800&display=swap" rel="stylesheet">
    <style>
        :root {
            --toyota-red: #EB0A1E;
            --toyota-black: #000000;
            --toyota-white: #FFFFFF;
        }

        body {
            font-family: 'Inter', sans-serif;
            background-color: var(--toyota-white);
            color: var(--toyota-black);
            scroll-behavior: smooth;
        }

        .bg-toyota-red { background-color: var(--toyota-red); }
        .text-toyota-red { color: var(--toyota-red); }
        
        .pillar-section {
            border-left: 1px solid #eee;
            padding-left: 2rem;
            margin-bottom: 6rem;
            position: relative;
        }

        .pillar-section::before {
            content: '';
            position: absolute;
            left: -2px;
            top: 0;
            height: 50px;
            width: 3px;
            background-color: var(--toyota-red);
        }

        .answer-highlight {
            background-color: #fdf2f2;
            border-left: 4px solid var(--toyota-red);
            padding: 2.5rem;
            margin-top: 2rem;
            font-style: italic;
            font-size: 1.15rem;
            line-height: 1.6;
        }

        .sport-card {
            transition: all 0.4s cubic-bezier(0.175, 0.885, 0.32, 1.275);
            background: #111;
            color: white;
            border: 1px solid #222;
        }

        .sport-card:hover {
            transform: translateY(-10px);
            border-color: var(--toyota-red);
            box-shadow: 0 20px 40px rgba(235, 10, 30, 0.2);
        }

        @keyframes rotate {
            from { transform: rotateY(0deg); }
            to { transform: rotateY(360deg); }
        }

        .globe-animation {
            animation: rotate 25s linear infinite;
            transform-style: preserve-3d;
        }

        .section-title {
            position: relative;
            display: inline-block;
            padding-bottom: 15px;
        }

        .section-title::after {
            content: '';
            position: absolute;
            left: 0;
            bottom: 0;
            width: 100px;
            height: 6px;
            background: var(--toyota-red);
        }

        .flag-icon {
            width: 24px;
            height: 16px;
            object-fit: cover;
            border-radius: 2px;
            display: inline-block;
            margin-right: 12px;
            vertical-align: middle;
            box-shadow: 0 1px 3px rgba(0,0,0,0.2);
        }
    </style>
</head>
<body class="overflow-x-hidden">

    <!-- Navegación -->
    <nav class="fixed w-full z-50 bg-white/95 backdrop-blur-md border-b border-gray-100">
        <div class="max-w-7xl mx-auto px-6 h-20 flex items-center justify-between">
            <div class="flex items-center gap-2">
                <svg width="40" height="40" viewBox="0 0 100 100" fill="none">
                    <ellipse cx="50" cy="50" rx="48" ry="35" stroke="#EB0A1E" stroke-width="5"/>
                    <ellipse cx="50" cy="50" rx="15" ry="30" stroke="#EB0A1E" stroke-width="5"/>
                    <ellipse cx="50" cy="35" rx="35" ry="20" stroke="#EB0A1E" stroke-width="5"/>
                </svg>
                <span class="text-2xl font-black tracking-tighter uppercase">Toyota</span>
            </div>
            <div class="hidden md:flex gap-8 text-[11px] font-bold uppercase tracking-widest">
                <a href="#identidad" class="hover:text-toyota-red transition-colors">Identidad Corporativa</a>
                <a href="#deportes" class="hover:text-toyota-red transition-colors">Pasión Deportiva</a>
                <a href="#global" class="hover:text-toyota-red transition-colors">Presencia Global</a>
            </div>
        </div>
    </nav>

    <!-- Hero -->
    <section class="h-[75vh] flex items-center justify-center text-center px-6 bg-black text-white relative">
        <div class="max-w-4xl relative z-10">
            <h1 class="text-6xl md:text-8xl font-black uppercase mb-6 leading-none tracking-tighter">ADN <br><span class="text-toyota-red">Imparable</span></h1>
            <p class="text-gray-400 text-lg md:text-2xl font-light max-w-3xl mx-auto leading-relaxed">
                Desde la visión de sus fundadores hasta el liderazgo mundial en movilidad sostenible y competencia extrema.
            </p>
        </div>
    </section>

    <!-- Sección Identidad Corporativa (Detallada según guía) -->
    <section id="identidad" class="py-32 bg-white">
        <div class="max-w-6xl mx-auto px-6">
            <div class="mb-24">
                <h2 class="text-5xl font-black uppercase mb-4 section-title tracking-tighter">Identidad Corporativa</h2>
                <p class="text-gray-500 text-xl italic mt-6">Un desglose exhaustivo de los pilares que definen el ser y el hacer de Toyota.</p>
            </div>
            
            <!-- 1. El Fundador -->
            <div class="pillar-section">
                <h3 class="text-4xl font-black uppercase mb-8 flex items-center gap-4">
                    <span class="text-toyota-red opacity-20 text-7xl italic">01</span> El Fundador
                </h3>
                <div class="text-gray-700 leading-relaxed text-xl space-y-6">
                    <p>
                        Kiichiro Toyoda no solo fundó una empresa de autos; fundó una cultura de **independencia tecnológica y riesgo calculado**. Su impacto en la marca fue la transición radical de los telares automáticos a los motores de combustión, estableciendo que Toyota siempre debe ser dueña de su propia ingeniería. 
                    </p>
                    <p>
                        Esta visión de "hacerlo nosotros mismos" es lo que permitió que Toyota no dependiera de patentes extranjeras en sus inicios, forjando un orgullo nacional japonés que se convirtió en un estándar global de excelencia técnica.
                    </p>
                </div>
                <div class="answer-highlight">
                    <h4 class="font-black uppercase text-xs tracking-widest text-toyota-red mb-4">Influencia en la identidad actual:</h4>
                    "Influye como el **Gen del Pionero**. La identidad de Toyota hoy se basa en no copiar a la competencia, sino en desarrollar soluciones únicas como el motor de hidrógeno o la tecnología híbrida de quinta generación, honrando la visión original de Kiichiro de autosuficiencia y valentía técnica."
                </div>
            </div>

            <!-- 2. Personas Claves -->
            <div class="pillar-section">
                <h3 class="text-4xl font-black uppercase mb-8 flex items-center gap-4">
                    <span class="text-toyota-red opacity-20 text-7xl italic">02</span> Personas Claves
                </h3>
                <div class="text-gray-700 leading-relaxed text-xl space-y-6">
                    <p>
                        En Toyota, el colaborador no es un simple operario, es un **pensador crítico**. El impacto en la marca reside en el sistema *Kaizen* (mejora continua) y el respeto por el factor humano. 
                    </p>
                    <p>
                        Cada empleado, desde la línea de montaje hasta la gerencia, tiene el poder y la responsabilidad de mejorar el proceso. Esto garantiza que la calidad no sea una imposición externa, sino un compromiso individual que se refleja en cada tornillo de nuestros vehículos. Es la democratización de la excelencia operativa.
                    </p>
                </div>
                <div class="answer-highlight">
                    <h4 class="font-black uppercase text-xs tracking-widest text-toyota-red mb-4">Influencia en la identidad actual:</h4>
                    "Influye a través del **Respeto y Empoderamiento**. La identidad corporativa proyecta una confianza inquebrantable porque el mercado sabe que detrás de cada vehículo hay miles de colaboradores autorizados para detener una línea de producción ante el más mínimo defecto. Es una identidad de honestidad operativa absoluta."
                </div>
            </div>

            <!-- 3. La Historia -->
            <div class="pillar-section">
                <h3 class="text-4xl font-black uppercase mb-8 flex items-center gap-4">
                    <span class="text-toyota-red opacity-20 text-7xl italic">03</span> La Historia
                </h3>
                <div class="text-gray-700 leading-relaxed text-xl space-y-6">
                    <p>
                        La historia de Toyota es la narrativa de la **resiliencia y el 'Ser del Producto'**. Desde el primer modelo AA hasta el dominio actual en las pistas más exigentes del mundo, el impacto ha sido la creación de productos que trascienden el tiempo. 
                    </p>
                    <p>
                        La historia ha forjado el concepto de que un Toyota no es una compra desechable, sino un compañero de vida diseñado para durar décadas y superar cualquier terreno, sin importar cuán hostil sea el entorno.
                    </p>
                </div>
                <div class="answer-highlight">
                    <h4 class="font-black uppercase text-xs tracking-widest text-toyota-red mb-4">Influencia en la identidad actual:</h4>
                    "Influye como un **Legado de Fiabilidad**. La identidad no se basa en modas efímeras, sino en lo 'probado'. La comunicación de marca resalta constantemente su pasado para validar que cada innovación nueva tiene el respaldo de un historial de éxito y resistencia inigualable en la industria."
                </div>
            </div>

            <!-- 4. Los Individuos -->
            <div class="pillar-section">
                <h3 class="text-4xl font-black uppercase mb-8 flex items-center gap-4">
                    <span class="text-toyota-red opacity-20 text-7xl italic">04</span> Los Individuos
                </h3>
                <div class="text-gray-700 leading-relaxed text-xl space-y-6">
                    <p>
                        Toyota entiende que el individuo (cliente, proveedor y stakeholder) busca **soluciones reales de vida**, no solo máquinas. El impacto es la personalización extrema del servicio y la creación de una comunidad global donde el usuario está en el centro.
                    </p>
                    <p>
                        Se enfoca en entender las necesidades específicas de cada región y de cada persona, asegurando que el individuo se sienta escuchado, comprendido y valorado por la corporación en cada punto de contacto.
                    </p>
                </div>
                <div class="answer-highlight">
                    <h4 class="font-black uppercase text-xs tracking-widest text-toyota-red mb-4">Influencia en la identidad actual:</h4>
                    "Influye en la **Fidelización y Cercanía**. La identidad corporativa se aleja de ser una entidad fría para mostrarse como un aliado del individuo. Esto se evidencia en servicios digitales y una atención post-venta que priorizan la paz mental del usuario por encima de la transacción comercial."
                </div>
            </div>

            <!-- 5. La Sociedad -->
            <div class="pillar-section">
                <h3 class="text-4xl font-black uppercase mb-8 flex items-center gap-4">
                    <span class="text-toyota-red opacity-20 text-7xl italic">05</span> La Sociedad
                </h3>
                <div class="text-gray-700 leading-relaxed text-xl space-y-6">
                    <p>
                        El impacto social de Toyota se resume en la **Movilidad para Todos y Valores Compartidos**. La marca lidera la transición hacia una sociedad descarbonizada a través de su ambiciosa estrategia 'Beyond Zero'. 
                    </p>
                    <p>
                        Su impacto radica en entender que el progreso industrial debe ser un motor de bienestar ambiental y social. Toyota actúa no solo como fabricante, sino como un ciudadano global responsable que invierte en el futuro del planeta.
                    </p>
                </div>
                <div class="answer-highlight">
                    <h4 class="font-black uppercase text-xs tracking-widest text-toyota-red mb-4">Influencia en la identidad actual:</h4>
                    "Influye como **Responsabilidad Ética y Propósito**. La identidad de Toyota hoy es la de un líder que guía a la sociedad hacia un futuro mejor. No fabricamos autos por fabricar; lo hacemos para mejorar la calidad de vida, lo cual genera una conexión emocional profunda con los valores de las nuevas generaciones."
                </div>
            </div>
        </div>
    </section>

    <!-- Sección Deportes Expandida (10 disciplinas) -->
    <section id="deportes" class="py-32 bg-zinc-900 text-white">
        <div class="max-w-7xl mx-auto px-6">
            <div class="text-center mb-20">
                <h2 class="text-5xl font-black uppercase mb-4 tracking-tighter">Pasión por el <span class="text-toyota-red">Deporte</span></h2>
                <p class="text-gray-400 text-lg">Más allá de la velocidad: Toyota es un pilar en la cultura deportiva mundial.</p>
            </div>

            <div class="grid grid-cols-1 md:grid-cols-2 lg:grid-cols-3 gap-8">
                <!-- 1. WRC -->
                <div class="sport-card p-8 border border-zinc-800 rounded-sm">
                    <h3 class="text-2xl font-black uppercase mb-4 text-toyota-red">WRC (Rally)</h3>
                    <p class="text-gray-400 text-sm leading-relaxed mb-6">El terreno donde el GR Yaris nació. Dominamos los caminos más difíciles para perfeccionar nuestra tracción integral.</p>
                </div>
                <!-- 2. WEC -->
                <div class="sport-card p-8 border border-zinc-800 rounded-sm">
                    <h3 class="text-2xl font-black uppercase mb-4 text-toyota-red">WEC (Resistencia)</h3>
                    <p class="text-gray-400 text-sm leading-relaxed mb-6">Múltiples victorias en Le Mans. Aquí probamos la eficiencia de nuestros motores híbridos bajo condiciones extremas.</p>
                </div>
                <!-- 3. Dakar -->
                <div class="sport-card p-8 border border-zinc-800 rounded-sm">
                    <h3 class="text-2xl font-black uppercase mb-4 text-toyota-red">Rally Dakar</h3>
                    <p class="text-gray-400 text-sm leading-relaxed mb-6">La Toyota Hilux es la reina de las dunas, demostrando que la fiabilidad es nuestra mayor ventaja competitiva.</p>
                </div>
                <!-- 4. NFL -->
                <div class="sport-card p-8 border border-zinc-800 rounded-sm">
                    <h3 class="text-2xl font-black uppercase mb-4 text-toyota-red">NFL (EE.UU.)</h3>
                    <p class="text-gray-400 text-sm leading-relaxed mb-6">Socio automotriz oficial. Compartimos la disciplina, la estrategia y la fuerza del fútbol americano profesional.</p>
                </div>
                <!-- 5. Surf -->
                <div class="sport-card p-8 border border-zinc-800 rounded-sm">
                    <h3 class="text-2xl font-black uppercase mb-4 text-toyota-red">WSL (Surf)</h3>
                    <p class="text-gray-400 text-sm leading-relaxed mb-6">Apoyamos el estilo de vida activo y la conservación de los océanos a través del patrocinio mundial del surf.</p>
                </div>
                <!-- 6. Fútbol Sudamericano -->
                <div class="sport-card p-8 border border-zinc-800 rounded-sm">
                    <h3 class="text-2xl font-black uppercase mb-4 text-toyota-red">Conmebol</h3>
                    <p class="text-gray-400 text-sm leading-relaxed mb-6">Un vínculo histórico con la Copa Libertadores, uniendo la pasión del fútbol con la movilidad del continente.</p>
                </div>
                <!-- 7. Paralímpicos -->
                <div class="sport-card p-8 border border-zinc-800 rounded-sm">
                    <h3 class="text-2xl font-black uppercase mb-4 text-toyota-red">Paralímpicos</h3>
                    <p class="text-gray-400 text-sm leading-relaxed mb-6">Movilidad inclusiva. Ayudamos a los atletas a superar barreras físicas con tecnologías de asistencia personal.</p>
                </div>
                <!-- 8. NASCAR -->
                <div class="sport-card p-8 border border-zinc-800 rounded-sm">
                    <h3 class="text-2xl font-black uppercase mb-4 text-toyota-red">NASCAR</h3>
                    <p class="text-gray-400 text-sm leading-relaxed mb-6">Velocidad y precisión en los óvalos americanos con el Toyota Camry, demostrando potencia pura.</p>
                </div>
                <!-- 9. Super GT -->
                <div class="sport-card p-8 border border-zinc-800 rounded-sm">
                    <h3 class="text-2xl font-black uppercase mb-4 text-toyota-red">Super GT Japón</h3>
                    <p class="text-gray-400 text-sm leading-relaxed mb-6">Orgullo nacional japonés. Donde el GR Supra compite contra los mejores deportivos del mundo.</p>
                </div>
                <!-- 10. Baloncesto NBA -->
                <div class="sport-card p-8 border border-zinc-800 rounded-sm">
                    <h3 class="text-2xl font-black uppercase mb-4 text-toyota-red">NBA Partnerships</h3>
                    <p class="text-gray-400 text-sm leading-relaxed mb-6">Presencia en estadios y apoyo a equipos clave, integrando la marca en el dinamismo del baloncesto global.</p>
                </div>
            </div>
        </div>
    </section>

    <!-- Sección Presencia Global con Globo y Banderas -->
    <section id="global" class="py-32 bg-white">
        <div class="max-w-7xl mx-auto px-6">
            <div class="text-center mb-24">
                <h2 class="text-5xl font-black uppercase mb-4 section-title tracking-tighter">Presencia <span class="text-toyota-red">Global</span></h2>
                <p class="text-gray-500 text-lg italic">Uniendo culturas a través de un mismo estándar de calidad.</p>
            </div>
            
            <div class="flex flex-col lg:flex-row items-center justify-between gap-20">
                <!-- Globo Terraqueo SVG Animado -->
                <div class="globe-container w-80 h-80 md:w-[480px] md:h-[480px] relative">
                    <svg viewBox="0 0 100 100" class="globe-animation w-full h-full drop-shadow-2xl">
                        <defs>
                            <radialGradient id="grad" cx="50%" cy="50%" r="50%" fx="50%" fy="50%">
                                <stop offset="0%" style="stop-color:#ffffff;stop-opacity:1" />
                                <stop offset="100%" style="stop-color:#f5f5f5;stop-opacity:1" />
                            </radialGradient>
                        </defs>
                        <circle cx="50" cy="50" r="48" fill="url(#grad)" stroke="#ddd" stroke-width="0.5"/>
                        <path d="M20,45 Q35,25 55,20 T85,45 T55,85 T20,45" fill="none" stroke="#EB0A1E" stroke-width="0.3" stroke-dasharray="1 1"/>
                        <!-- Puntos de presencia -->
                        <circle cx="28" cy="42" r="1.5" fill="#EB0A1E" /> <!-- Colombia -->
                        <circle cx="55" cy="35" r="1.5" fill="#EB0A1E" /> <!-- Europa -->
                        <circle cx="78" cy="48" r="1.5" fill="#EB0A1E" /> <!-- Japón -->
                        <circle cx="50" cy="50" r="48" fill="none" stroke="black" stroke-width="1.5"/>
                    </svg>
                </div>

                <!-- Lista de Regiones con Banderas -->
                <div class="flex-1 grid grid-cols-1 md:grid-cols-2 gap-8 text-left">
                    <div class="p-8 bg-zinc-50 border-t-4 border-toyota-red rounded-sm">
                        <h4 class="font-black text-xl uppercase mb-6 tracking-tighter">Región Américas</h4>
                        <ul class="text-sm text-gray-700 space-y-4 font-bold uppercase tracking-widest">
                            <li class="flex items-center"><img src="https://flagcdn.com/w40/co.png" class="flag-icon" alt="CO"> Colombia</li>
                            <li class="flex items-center"><img src="https://flagcdn.com/w40/us.png" class="flag-icon" alt="US"> Estados Unidos</li>
                            <li class="flex items-center"><img src="https://flagcdn.com/w40/br.png" class="flag-icon" alt="BR"> Brasil</li>
                            <li class="flex items-center"><img src="https://flagcdn.com/w40/ar.png" class="flag-icon" alt="AR"> Argentina</li>
                            <li class="flex items-center"><img src="https://flagcdn.com/w40/mx.png" class="flag-icon" alt="MX"> México</li>
                        </ul>
                    </div>
                    <div class="p-8 bg-zinc-50 border-t-4 border-toyota-red rounded-sm">
                        <h4 class="font-black text-xl uppercase mb-6 tracking-tighter">Eurasia & Pacífico</h4>
                        <ul class="text-sm text-gray-700 space-y-4 font-bold uppercase tracking-widest">
                            <li class="flex items-center"><img src="https://flagcdn.com/w40/jp.png" class="flag-icon" alt="JP"> Japón (Global HQ)</li>
                            <li class="flex items-center"><img src="https://flagcdn.com/w40/de.png" class="flag-icon" alt="DE"> Alemania</li>
                            <li class="flex items-center"><img src="https://flagcdn.com/w40/gb.png" class="flag-icon" alt="GB"> Reino Unido</li>
                            <li class="flex items-center"><img src="https://flagcdn.com/w40/au.png" class="flag-icon" alt="AU"> Australia</li>
                            <li class="flex items-center"><img src="https://flagcdn.com/w40/th.png" class="flag-icon" alt="TH"> Tailandia</li>
                        </ul>
                    </div>
                    <div class="col-span-1 md:col-span-2 bg-black text-white p-10 rounded-sm">
                        <p class="text-base font-light leading-relaxed">
                            Toyota está presente en más de <span class="text-toyota-red font-black">170 mercados</span>. Cada bandera no es solo un territorio comercial, es un compromiso con la sociedad local para impulsar el progreso y la movilidad sostenible.
                        </p>
                    </div>
                </div>
            </div>
        </div>
    </section>

    <!-- Footer -->
    <footer class="bg-black text-white py-24 border-t border-zinc-900">
        <div class="max-w-7xl mx-auto px-6 text-center">
            <div class="flex justify-center mb-12">
                <svg width="60" height="60" viewBox="0 0 100 100" fill="none">
                    <ellipse cx="50" cy="50" rx="48" ry="35" stroke="white" stroke-width="4"/>
                    <ellipse cx="50" cy="50" rx="15" ry="30" stroke="white" stroke-width="4"/>
                    <ellipse cx="50" cy="35" rx="35" ry="20" stroke="white" stroke-width="4"/>
                </svg>
            </div>
            <p class="text-gray-500 text-[10px] tracking-[0.5em] uppercase font-bold mb-10">Beyond Zero - Start Your Impossible</p>
            <p class="text-[9px] text-zinc-700 uppercase tracking-widest">© 2026 Análisis de Identidad Corporativa Toyota Global - Documento Estructural Completo</p>
        </div>
    </footer>

</body>
</html>
