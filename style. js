// 20 PREGUNTAS EN 4 BLOQUES DE 5 (4 opciones A, B, C, D cada una)
// Puntajes no obvios cuya suma máxima es exactamente 100 puntos (20 preguntas x 5 pts máx).
const QUESTIONS = [
    // --- BLOQUE 1: VIDEOJUEGOS (1 al 5) ---
    {
        block: "Bloque 1 de 4",
        category: "Videojuegos",
        question: "¿Con qué personaje te identificás más?",
        options: [
            { letter: "A", text: "Ohma Tokita", points: 3, reaction: "La búsqueda de fuerza y el impulso están presentes: +3 pts." },
            { letter: "B", text: "Shoya Ishida", points: 3, reaction: "La culpa por errores y lo social pesan fuerte: +3 pts." },
            { letter: "C", text: "Otro personaje", points: 1, reaction: "Un camino distinto al de ellos: +1 pt." },
            { letter: "D", text: "Ambos por igual", points: 5, reaction: "Fuerza, impulso, culpa y lo social conviven en el mismo paquete: +5 pts." }
        ]
    },
    {
        block: "Bloque 1 de 4",
        category: "Videojuegos",
        question: "¿Qué es lo que más deseás conseguir en tu vida?",
        options: [
            { letter: "A", text: "Alcanzar el éxito y cumplir mis metas", points: 2, reaction: "Meta ambiciosa, aunque distinta al foco principal: +2 pts." },
            { letter: "B", text: "Vivir tranquilo, libre y rodeado de personas importantes", points: 5, reaction: "Paz, libertad y los tuyos cerca: +5 pts." },
            { letter: "C", text: "Vivir aventuras y conocer nuevos lugares", points: 3, reaction: "Moverse y descubrir también suma: +3 pts." },
            { letter: "D", text: "Dejar una huella importante en el mundo", points: 1, reaction: "Pensar en grande, desde otro ángulo: +1 pt." }
        ]
    },
    {
        block: "Bloque 1 de 4",
        category: "Videojuegos",
        question: "Si pudieras cambiar algo de tu pasado, ¿qué sería?",
        options: [
            { letter: "A", text: "Todos mis errores, acciones y cosas malas que dije", points: 5, reaction: "Lo que más pesa revisar es lo que lastimó o falló: +5 pts." },
            { letter: "B", text: "Un momento puntual que cambió el rumbo", points: 3, reaction: "Un instante bisagra: +3 pts." },
            { letter: "C", text: "No cambiaría nada, todo forma parte del camino", points: 1, reaction: "Aceptación total sin tocar el pasado: +1 pt." },
            { letter: "D", text: "Una oportunidad que dejé pasar", points: 2, reaction: "El 'qué hubiera pasado' en otro terreno: +2 pts." }
        ]
    },
    {
        block: "Bloque 1 de 4",
        category: "Videojuegos",
        question: "¿Cómo preferís jugar cuando tenés el control en tus manos?",
        options: [
            { letter: "A", text: "Entrando directo a probar límites y ver hasta dónde llego", points: 5, reaction: "Ir a fondo y probar resistencia: +5 pts." },
            { letter: "B", text: "Analizando cada detalle antes de mover ficha", points: 3, reaction: "Lectura previa de la partida: +3 pts." },
            { letter: "C", text: "Acompañando y cubriendo las espaldas del grupo", points: 4, reaction: "Estar atento a lo que necesita el resto: +4 pts." },
            { letter: "D", text: "Haciendo lo mío sin complicarme demasiado", points: 2, reaction: "Partida tranquila: +2 pts." }
        ]
    },
    {
        block: "Bloque 1 de 4",
        category: "Videojuegos",
        question: "¿Qué rol sentís que te representa más dentro de una partida?",
        options: [
            { letter: "A", text: "Atacante: causar el mayor daño posible", points: 3, reaction: "Impacto directo: +3 pts." },
            { letter: "B", text: "Estratega: pensar cada movimiento", points: 4, reaction: "Calcular cada paso: +4 pts." },
            { letter: "C", text: "Tanque: proteger y resistir por el equipo", points: 5, reaction: "Aguantar la presión por los demás: +5 pts." },
            { letter: "D", text: "Apoyo: ayudar a los demás desde atrás", points: 2, reaction: "Respaldo constante: +2 pts." }
        ]
    },

    // --- BLOQUE 2: ANIME Y SERIES (6 al 10) ---
    {
        block: "Bloque 2 de 4",
        category: "Anime y series",
        question: "¿Qué característica preferirías tener en un equipo?",
        options: [
            { letter: "A", text: "Fuerza", points: 3, reaction: "Potencia bruta: +3 pts." },
            { letter: "B", text: "Inteligencia", points: 4, reaction: "Cabeza fría: +4 pts." },
            { letter: "C", text: "Velocidad", points: 5, reaction: "Reacción y desplazamiento al límite: +5 pts." },
            { letter: "D", text: "Resistencia", points: 2, reaction: "Aguante físico: +2 pts." }
        ]
    },
    {
        block: "Bloque 2 de 4",
        category: "Anime y series",
        question: "Si pudieras tener un poder sobrenatural, ¿cuál elegirías?",
        options: [
            { letter: "A", text: "Control del fuego", points: 3, reaction: "Chispa y potencia: +3 pts." },
            { letter: "B", text: "Control del agua", points: 2, reaction: "Fluir y adaptarse: +2 pts." },
            { letter: "C", text: "Teletransportación", points: 4, reaction: "Estar donde hace falta al instante: +4 pts." },
            { letter: "D", text: "Controlar la electricidad al 100%", points: 5, reaction: "Dominio eléctrico total: +5 pts." }
        ]
    },
    {
        block: "Bloque 2 de 4",
        category: "Anime y series",
        question: "¿Qué tipo de combates o escenas te enganchan más?",
        options: [
            { letter: "A", text: "Duelos directos donde nadie se guarda nada", points: 5, reaction: "Choque frontal sin filtro: +5 pts." },
            { letter: "B", text: "Peleas tácticas donde importa cada engaño", points: 4, reaction: "Juego mental: +4 pts." },
            { letter: "C", text: "Momentos donde alguien supera sus propios límites", points: 3, reaction: "Romper el techo propio: +3 pts." },
            { letter: "D", text: "Escenas de diálogo y tensión antes de la acción", points: 2, reaction: "La calma antes de la tormenta: +2 pts." }
        ]
    },
    {
        block: "Bloque 2 de 4",
        category: "Anime y series",
        question: "¿Qué te hace volver a ver o recordar una serie con cariño?",
        options: [
            { letter: "A", text: "La evolución de los personajes a lo largo de la historia", points: 5, reaction: "Ver cómo cambian y crecen: +5 pts." },
            { letter: "B", text: "Los momentos compartidos entre compañeros", points: 4, reaction: "El lazo entre personajes: +4 pts." },
            { letter: "C", text: "La música y la atmósfera de cada arco", points: 2, reaction: "Ambientación que queda grabada: +2 pts." },
            { letter: "D", text: "Los giros inesperados de la trama", points: 3, reaction: "Sorpresa bien armada: +3 pts." }
        ]
    },
    {
        block: "Bloque 2 de 4",
        category: "Anime y series",
        question: "Cuando un personaje carga con culpas del pasado, ¿qué esperás que haga?",
        options: [
            { letter: "A", text: "Que intente enmendarlo con hechos, aunque cueste", points: 5, reaction: "Reparar con acciones reales: +5 pts." },
            { letter: "B", text: "Que se aísle para no lastimar a nadie más", points: 2, reaction: "El impulso de apartarse: +2 pts." },
            { letter: "C", text: "Que encuentre a alguien que lo escuche y lo acompañe", points: 4, reaction: "No cargarlo completamente solo: +4 pts." },
            { letter: "D", text: "Que lo use como combustible para hacerse invencible", points: 3, reaction: "Convertir el peso en empuje: +3 pts." }
        ]
    },

    // --- BLOQUE 3: PERSONALIDAD Y VÍNCULOS (11 al 15) ---
    {
        block: "Bloque 3 de 4",
        category: "Personalidad y vínculos",
        question: "Si alguien te dedica una canción, ¿qué pensarías?",
        options: [
            { letter: "A", text: "Que seguramente tiene un significado especial", points: 4, reaction: "Hay intención detrás de la elección: +4 pts." },
            { letter: "B", text: "Que simplemente quiere compartir algo que le gusta", points: 2, reaction: "Compartir por gusto propio: +2 pts." },
            { letter: "C", text: "Que quizá intenta decir algo indirectamente", points: 3, reaction: "Leer entre líneas: +3 pts." },
            { letter: "D", text: "Que es un lindo detalle, independientemente del motivo", points: 5, reaction: "Valorar el gesto sin darle vueltas de más: +5 pts." }
        ]
    },
    {
        block: "Bloque 3 de 4",
        category: "Personalidad y vínculos",
        question: "¿Qué harías si alguien en quien confías te traicionara?",
        options: [
            { letter: "A", text: "Perdonarla inmediatamente", points: 1, reaction: "Perdón de entrada: +1 pt." },
            { letter: "B", text: "Hablar e intentar solucionar las cosas", points: 3, reaction: "Intentar conversarlo primero: +3 pts." },
            { letter: "C", text: "Darle una segunda oportunidad", points: 2, reaction: "Dar margen otra vez: +2 pts." },
            { letter: "D", text: "Alejarme definitivamente", points: 5, reaction: "Corte limpio cuando se rompe la confianza: +5 pts." }
        ]
    },
    {
        block: "Bloque 3 de 4",
        category: "Personalidad y vínculos",
        question: "¿Cómo sueles manejar tus sentimientos?",
        options: [
            { letter: "A", text: "Expreso lo que siento abiertamente", points: 2, reaction: "Abrir todo desde el primer momento: +2 pts." },
            { letter: "B", text: "Me guardo las cosas, aunque a veces necesito hablar con alguien", points: 5, reaction: "Aguantar por dentro hasta buscar a alguien de confianza: +5 pts." },
            { letter: "C", text: "Intento distraerme para no pensar en ellas", points: 3, reaction: "Buscar aire para despejar: +3 pts." },
            { letter: "D", text: "Depende de la persona y de la situación", points: 4, reaction: "Medir según el momento y con quién: +4 pts." }
        ]
    },
    {
        block: "Bloque 3 de 4",
        category: "Personalidad y vínculos",
        question: "Si una persona importante para vos estuviera pasando por un momento difícil, ¿qué harías?",
        options: [
            { letter: "A", text: "Hablar, ayudarla en todo lo que pueda, aconsejarla y estar con ella", points: 5, reaction: "Estar presente y acompañar en serio: +5 pts." },
            { letter: "B", text: "Darle espacio para que lo procese y aparecer si lo pide", points: 3, reaction: "Respetar tiempos sin desaparecer: +3 pts." },
            { letter: "C", text: "Intentar sacarle una sonrisa con otra cosa", points: 4, reaction: "Aliviar el peso un rato: +4 pts." },
            { letter: "D", text: "Resolver lo que esté a mi alcance de forma práctica", points: 2, reaction: "Manos a la obra: +2 pts." }
        ]
    },
    {
        block: "Bloque 3 de 4",
        category: "Personalidad y vínculos",
        question: "¿Qué sentís que hace más fuerte una amistad de verdad?",
        options: [
            { letter: "A", text: "La diversión y las risas compartidas", points: 3, reaction: "Reírse juntos siempre suma: +3 pts." },
            { letter: "B", text: "La confianza mutua", points: 4, reaction: "Saber en quién apoyarse: +4 pts." },
            { letter: "C", text: "La compañía constante en los buenos y malos momentos", points: 5, reaction: "Estar ahí cuando toca: +5 pts." },
            { letter: "D", text: "La lealtad pase lo que pase", points: 4, reaction: "No soltar cuando se complica: +4 pts." }
        ]
    },

    // --- BLOQUE 4: GUSTOS, AFECTO Y CONEXIÓN (16 al 20) ---
    {
        block: "Bloque 4 de 4",
        category: "Gustos, afecto y conexión",
        question: "¿Qué detalle cotidiano te suele levantar el ánimo cuando andás pesado?",
        options: [
            { letter: "A", text: "Un buen chiste o charla que me haga reír", points: 4, reaction: "El humor siempre descomprime: +4 pts." },
            { letter: "B", text: "Un abrazo o un dulce", points: 3, reaction: "Un gesto simple y cálido: +3 pts." },
            { letter: "C", text: "Que alguien recuerde algo importante para mí", points: 5, reaction: "Que presten atención a lo que importa: +5 pts." },
            { letter: "D", text: "Que alguien me acompañe un rato", points: 4, reaction: "Hacer compañía sin apuro: +4 pts." }
        ]
    },
    {
        block: "Bloque 4 de 4",
        category: "Gustos, afecto y conexión",
        question: "¿Cómo preferís pasar un rato libre cuando querés bajar revoluciones?",
        options: [
            { letter: "A", text: "Tranqui en casa, viendo algo o jugando sin presiones", points: 5, reaction: "Descanso real sin apuros: +5 pts." },
            { letter: "B", text: "Charlando largo con alguien de confianza", points: 4, reaction: "Buena conversación: +4 pts." },
            { letter: "C", text: "Escuchando música o pensando ideas", points: 3, reaction: "Espacio propio para ordenar la cabeza: +3 pts." },
            { letter: "D", text: "Saliendo a dar una vuelta corta", points: 2, reaction: "Cambiar de aire: +2 pts." }
        ]
    },
    {
        block: "Bloque 4 de 4",
        category: "Gustos, afecto y conexión",
        question: "¿Qué te genera más confianza al conocer mejor a alguien?",
        options: [
            { letter: "A", text: "Que sea auténtico y no actúe para quedar bien", points: 5, reaction: "Sinceridad sin caretas: +5 pts." },
            { letter: "B", text: "Que escuche de verdad cuando hablás", points: 4, reaction: "Escucha activa: +4 pts." },
            { letter: "C", text: "Que tenga humor y buena energía", points: 3, reaction: "Buena vibra: +3 pts." },
            { letter: "D", text: "Que cumpla con lo que dice", points: 4, reaction: "Coherencia entre palabra y hecho: +4 pts." }
        ]
    },
    {
        block: "Bloque 4 de 4",
        category: "Gustos, afecto y conexión",
        question: "¿Qué es lo que más te llama la atención de una chica?",
        options: [
            { letter: "A", text: "Que tenga mucho sentido del humor", points: 3, reaction: "El humor pesa bastante: +3 pts." },
            { letter: "B", text: "Que tenga un carácter fuerte", points: 3, reaction: "Tener carácter marca presencia: +3 pts." },
            { letter: "C", text: "La atracción física y la personalidad", points: 4, reaction: "Físico y forma de ser juntos: +4 pts." },
            { letter: "D", text: "Una combinación de todo lo anterior", points: 5, reaction: "Divertida, con carácter, personalidad y atractivo: +5 pts." }
        ]
    },
    {
        block: "Bloque 4 de 4",
        category: "Gustos, afecto y conexión",
        question: "¿Qué hace que quieras conservar una conexión especial con alguien?",
        options: [
            { letter: "A", text: "La confianza", points: 3, reaction: "La confianza es clave: +3 pts." },
            { letter: "B", text: "El tiempo que pasamos juntos", points: 4, reaction: "Compartir momentos suma un montón: +4 pts." },
            { letter: "C", text: "El cariño demostrado con acciones", points: 4, reaction: "Los hechos hablan claro: +4 pts." },
            { letter: "D", text: "Todas las anteriores", points: 5, reaction: "Tiempo compartido y cariño demostrado con acciones (más la base): +5 pts." }
        ]
    }
];

// 1. PREMIOS GENERALES (según puntaje de 0 a 100)
const GENERAL_REWARDS = [
    {
        minScore: 90,
        badge: "👑",
        tier: "PREMIO GENERAL • NIVEL LEYENDA",
        title: "Sintonía Casi Total",
        quote: "“No hace falta acertar por casualidad cuando hay conexión real con la forma de pensar y sentir.”",
        reaction: "Puntaje altísimo en la encuesta. ¡Tremendo recorrido!",
        accent: "#f2cc60"
    },
    {
        minScore: 70,
        badge: "⚡",
        tier: "PREMIO GENERAL • NIVEL ALTO",
        title: "Buena Lectura",
        quote: "“A veces se duda un toque, pero el rumbo general está bien encaminado.”",
        reaction: "Muy buen resultado general en las 20 preguntas.",
        accent: "#3fb950"
    },
    {
        minScore: 45,
        badge: "🧭",
        tier: "PREMIO GENERAL • NIVEL INTERMEDIO",
        title: "Punto de Equilibrio",
        quote: "“Entre respuestas directas y otras más impredecibles, siempre queda algo interesante.”",
        reaction: "Puntaje intermedio: un recorrido bien variado.",
        accent: "#58a6ff"
    },
    {
        minScore: 0,
        badge: "🌱",
        tier: "PREMIO GENERAL • NIVEL INICIAL",
        title: "Camino Por Descubrir",
        quote: "“No siempre se acierta a la primera, y eso también forma parte del juego.”",
        reaction: "Puntaje inicial: podés volver a intentarlo cuando quieras.",
        accent: "#ff7b72"
    }
];

// 2. PREMIOS SECRETOS (por combinaciones o patrones de respuestas)
function evaluateSecretReward(answers) {
    // answers es un array de objetos: { questionIndex, letter, points, category }
    const letters = answers.map(a => a.letter);

    // Secreto 1: elegir la opción D en las últimas 3 preguntas (18, 19 y 20 -> índices 17, 18, 19)
    const lastThreeAreD =
        letters[17] === "D" &&
        letters[18] === "D" &&
        letters[19] === "D";

    if (lastThreeAreD) {
        return {
            title: "Cierre de Oro (D - D - D)",
            desc: "Elegiste la opción D en las últimas tres preguntas seguidas, cerrando el tramo final con todo."
        };
    }

    // Secreto 2: elegir la opción A en las primeras 3 preguntas (índices 0, 1, 2)
    const firstThreeAreA =
        letters[0] === "A" &&
        letters[1] === "A" &&
        letters[2] === "A";

    if (firstThreeAreA) {
        return {
            title: "Arranque Frontal (A - A - A)",
            desc: "Arrancaste las tres primeras preguntas marcando siempre la A."
        };
    }

    // Secreto 3: sumar 22 o más puntos en el Bloque 3 (Personalidad y vínculos, índices 10 a 14)
    const block3Score = answers
        .filter(a => a.questionIndex >= 10 && a.questionIndex <= 14)
        .reduce((acc, item) => acc + item.points, 0);

    if (block3Score >= 22) {
        return {
            title: "Radar de Vínculos Activado",
            desc: `Sumaste ${block3Score}/25 puntos en Personalidad y vínculos.`
        };
    }

    return null;
}

// 3. PREMIOS ESPECIALES (Zaira, Naty y tu hija favorita con récord en localStorage)
const RECORD_STORAGE_KEY = "encuesta_hija_favorita_record_v1";

const ZAIRA_MESSAGE = `No importa qué puntuación hayas sacado. Sea buena, mala o incluso si no acertaste casi ninguna, eso realmente no importa.

Todos cometemos errores. A veces pensamos que una respuesta es la correcta y resulta que no lo era, y está bien. No siempre tenemos que acertar en todo.

Pero ¿sabes cuál es la mejor puntuación que podrías haber conseguido? Tener tu compañía y poder contar con vos a mi lado.

Te agradezco de por vida que seas mi mejor amiga, que estés conmigo y que me acompañes a pesar de todas las dificultades y de las cosas que a veces me toca pasar.

Sinceramente, no quisiera imaginar mi vida sin tu amistad. Me dolería muchísimo que algún día dejaras de formar parte de ella.

Te amo demasiado, Zaira, boluda. JAJAJA. ❤️

Sos literalmente mi mejor amiga, una persona que valoro muchísimo y que nunca quisiera perder.

Gracias por ser vos, por acompañarme y por formar parte de mi vida.

No necesitás sacar 100 puntos para demostrar nada. Para mí, tu amistad ya es una puntuación perfecta.`;

const NATY_MESSAGE = `Nati, sos una persona genial, de verdad.

De lo poquito que te voy conociendo, puedo decir que sos una chica espectacular: linda, graciosa, fuerte y con una personalidad increíble. Yo diría que sos una persona bastante completa.

Admiro mucho tu carácter. A pesar de todas las cosas que te están pasando, tus estudios y las dificultades de tu vida cotidiana, seguís adelante. Y eso, sinceramente, me sorprende y me genera muchísima admiración.

No sé cómo explicártelo con palabras, porque siento que me quedo corto. Te re admiro, piba. Sos una persona que vale muchísimo.

Y gracias también por haberme escuchado en esos momentos en los que no estaba bien. Gracias por darme un espacio para hablar y por no ignorar lo que estaba pasando. Valoro muchísimo que hayas estado ahí y que hayas confiado en mí para escucharme.

Te amo, Nati. Sos una re chica, amiga. ❤️

De verdad quisiera conocerte mucho más, ya sea virtualmente o, si algún día se da la oportunidad, en persona. Porque, amiga, piba, ¡sos genial!

Y no, decirte que sos un 10 de 10 sería quedarme cortísimo. Sos un MIL DE 10, guacha. JAJAJA.

Gracias por ser como sos y por haber aparecido en mi vida.

Nunca dejes de reconocer lo valiosa que sos. Te re admiro y te re quiero, Nati. ❤️`;

const HIJA_FAVORITA_MESSAGE = `Sos una chica grandiosa, pero por favor... ¡¿QUÉ ESTÁ PASANDO?! JAJAJA.

Le estás ganando a medio mundo. ¡Incluso a personas que me conocen en persona! Vos ni siquiera me conocés cara a cara, no sabés completamente cómo soy, y aun así estás consiguiendo las mejores puntuaciones de todas.

Dale, ¿qué onda? ¿Qué está pasando? ¿Literalmente saliste de mi sangre, de mi huevo o qué? JAJAJA. ¡Pará un poco!

Te estás convirtiendo en el TOP GLOBAL de mi persona. No sé si sentirme orgulloso o empezar a sospechar que tenés acceso a mis pensamientos. 😭

Pero hablando en serio, sos una chica increíble y me alegra mucho haberte llamado mi hija favorita.

Te amo, hijita mía. ❤️

Aunque todavía no nos conozcamos completamente, me gustaría tener la oportunidad de conocer algún día a esa persona que terminó convirtiéndose en mi hija favorita, ya sea en persona o de alguna otra manera.

Y recuerda: podés ganar todos los cuestionarios que quieras, pero el título de hija favorita ya lo tenés asegurado.

Atentamente: tu padre virtual, orgulloso y ligeramente preocupado por el TOP GLOBAL que acaba de criar. 🏆`;

function normalizeText(text) {
    return (text || "")
        .trim()
        .toLowerCase()
        .normalize("NFD")
        .replace(/[\u0300-\u036f]/g, "")
        .replace(/\s+/g, " ");
}

function detectSpecialProfile(rawName) {
    const norm = normalizeText(rawName);
    if (!norm) return null;

    if (norm === "zaira") {
        return {
            key: "zaira",
            header: "💙 Mensaje Especial — Para mi mejor amiga, Zaira",
            hint: "Perfil de Zaira detectado."
        };
    }

    if (norm === "naty" || norm === "nati") {
        return {
            key: "naty",
            header: "🌷 Mensaje Especial — Para mi querida Nati",
            hint: "Perfil de Naty detectado."
        };
    }

    const daughterAliases = [
        "su hija favorita",
        "hija favorita",
        "mi hija favorita",
        "hija virtual"
    ];
    if (daughterAliases.includes(norm)) {
        return {
            key: "hija_favorita",
            header: "🏆 Mensaje Especial — Para mi hija favorita, mi hija virtual",
            hint: "Perfil de tu hija favorita detectado (con registro de récord histórico)."
        };
    }

    return null;
}

function loadDaughterRecord() {
    try {
        const raw = localStorage.getItem(RECORD_STORAGE_KEY);
        if (!raw) return { bestScore: 0, perfectCount: 0 };
        const parsed = JSON.parse(raw);
        return {
            bestScore: Number(parsed.bestScore) || 0,
            perfectCount: Number(parsed.perfectCount) || 0
        };
    } catch (_) {
        return { bestScore: 0, perfectCount: 0 };
    }
}

function updateDaughterRecord(currentScore, maxScore) {
    const prev = loadDaughterRecord();
    const isPerfect = currentScore === maxScore;
    const wasAlreadyPerfect = prev.perfectCount > 0;

    const updated = {
        bestScore: Math.max(prev.bestScore, currentScore),
        perfectCount: prev.perfectCount + (isPerfect ? 1 : 0)
    };

    try {
        localStorage.setItem(RECORD_STORAGE_KEY, JSON.stringify(updated));
    } catch (_) {
        // Si localStorage no está disponible, continuamos sin romper la vista
    }

    return {
        isPerfect,
        wasAlreadyPerfect,
        bestScore: updated.bestScore,
        perfectCount: updated.perfectCount
    };
}
// ESTADO DE LA ENCUESTA
let playerName = "";
let currentIndex = 0;
let score = 0;
let answersHistory = [];

const cardEl = document.querySelector(".app-card");
const startScreen = document.getElementById("start-screen");
const quizScreen = document.getElementById("quiz-screen");
const resultScreen = document.getElementById("result-screen");

const nameInput = document.getElementById("player-name-input");
const nameHint = document.getElementById("name-hint");

const questionCounter = document.getElementById("question-counter");
const blockPill = document.getElementById("block-pill");
const liveScore = document.getElementById("live-score");
const progressBar = document.getElementById("progress-bar");

const categoryTag = document.getElementById("category-tag");
const questionText = document.getElementById("question-text");
const optionsList = document.getElementById("options-list");
const feedbackBox = document.getElementById("feedback-box");
const feedbackText = document.getElementById("feedback-text");
const nextBtn = document.getElementById("next-btn");

nameInput.addEventListener("input", () => {
    const profile = detectSpecialProfile(nameInput.value);
    nameHint.textContent = profile ? profile.hint : "";
});

document.getElementById("start-btn").addEventListener("click", startSurvey);
nextBtn.addEventListener("click", handleNext);
document.getElementById("restart-btn").addEventListener("click", resetToStart);

function getMaxScore() {
    return QUESTIONS.reduce((sum, q) => sum + Math.max(...q.options.map(o => o.points)), 0);
}

function resetToStart() {
    quizScreen.classList.add("hidden");
    resultScreen.classList.add("hidden");
    startScreen.classList.remove("hidden");

    cardEl.style.borderColor = "#30363d";
    cardEl.style.boxShadow = "0 22px 55px rgba(0, 0, 0, 0.6)";
    questionCounter.textContent = `Pregunta 1 de ${QUESTIONS.length}`;
    blockPill.textContent = "Bloque 1 de 4";
    liveScore.textContent = `⭐ 0 / ${getMaxScore()} pts`;
    progressBar.style.width = "0%";
}

function startSurvey() {
    const typed = nameInput.value.trim();
    playerName = typed || "Participante";
    currentIndex = 0;
    score = 0;
    answersHistory = [];

    cardEl.style.borderColor = "#30363d";
    cardEl.style.boxShadow = "0 22px 55px rgba(0, 0, 0, 0.6)";

    startScreen.classList.add("hidden");
    resultScreen.classList.add("hidden");
    quizScreen.classList.remove("hidden");

    updateHeader();
    renderQuestion();
}

function updateHeader() {
    const total = QUESTIONS.length;
    const maxScore = getMaxScore();
    const q = QUESTIONS[currentIndex];

    questionCounter.textContent = `Pregunta ${currentIndex + 1} de ${total}`;
    blockPill.textContent = q.block;
    liveScore.textContent = `⭐ ${score} / ${maxScore} pts`;
    progressBar.style.width = `${(currentIndex / total) * 100}%`;
}

function renderQuestion() {
    const q = QUESTIONS[currentIndex];
    categoryTag.textContent = `${q.block} • ${q.category}`;
    questionText.textContent = q.question;
    optionsList.innerHTML = "";
    feedbackBox.classList.add("hidden");
    nextBtn.textContent = currentIndex === QUESTIONS.length - 1 ? "Ver resultado y premios 🏆" : "Siguiente →";

    q.options.forEach((opt) => {
        const btn = document.createElement("button");
        btn.className = "option-btn";
        btn.innerHTML = `<span class="option-letter">${opt.letter})</span><span>${opt.text}</span>`;
        btn.addEventListener("click", () => selectOption(btn, opt, q));
        optionsList.appendChild(btn);
    });
}

function selectOption(clickedBtn, opt, questionObj) {
    const allButtons = optionsList.querySelectorAll(".option-btn");
    allButtons.forEach((btn) => {
        btn.disabled = true;
        if (btn !== clickedBtn) {
            btn.classList.add("dimmed");
        }
    });

    clickedBtn.classList.add("selected");

    score += opt.points;
    answersHistory.push({
        questionIndex: currentIndex,
        letter: opt.letter,
        points: opt.points,
        category: questionObj.category
    });

    liveScore.textContent = `⭐ ${score} / ${getMaxScore()} pts`;

    cardEl.classList.remove("pulse-win");
    void cardEl.offsetWidth;
    cardEl.classList.add("pulse-win");

    feedbackText.textContent = opt.reaction;
    feedbackBox.classList.remove("hidden");
}

function handleNext() {
    currentIndex++;
    if (currentIndex < QUESTIONS.length) {
        updateHeader();
        renderQuestion();
    } else {
        progressBar.style.width = "100%";
        showFinalResults();
    }
}

function showFinalResults() {
    quizScreen.classList.add("hidden");
    resultScreen.classList.remove("hidden");

    const maxScore = getMaxScore();
    const reward = GENERAL_REWARDS.find(r => score >= r.minScore) || GENERAL_REWARDS[GENERAL_REWARDS.length - 1];

    document.getElementById("achievement-badge").textContent = reward.badge;
    document.getElementById("achievement-tier").textContent = reward.tier;
    document.getElementById("achievement-tier").style.color = reward.accent;
    document.getElementById("achievement-title").textContent = reward.title;
    document.getElementById("score-summary").textContent = `${playerName}: ${score} de ${maxScore} puntos`;
    document.getElementById("achievement-quote").textContent = reward.quote;
    document.getElementById("achievement-quote").style.borderLeftColor = reward.accent;
    document.getElementById("achievement-reaction").textContent = reward.reaction;

    // Premio secreto
    const secretBox = document.getElementById("secret-reward-box");
    const secretReward = evaluateSecretReward(answersHistory);
    if (secretReward) {
        document.getElementById("secret-title").textContent = secretReward.title;
        document.getElementById("secret-desc").textContent = secretReward.desc;
        secretBox.classList.remove("hidden");
    } else {
        secretBox.classList.add("hidden");
    }
// Premios especiales por nombre
    const specialBox = document.getElementById("special-person-box");
    const specialHeader = document.getElementById("special-header");
    const specialMessage = document.getElementById("special-message");
    const recordStatus = document.getElementById("record-status");

    const profile = detectSpecialProfile(playerName);
    recordStatus.classList.add("hidden");

    if (profile) {
        specialHeader.textContent = profile.header;
        specialBox.classList.remove("hidden");

        if (profile.key === "zaira") {
            specialMessage.textContent = ZAIRA_MESSAGE;
        } else if (profile.key === "naty") {
            specialMessage.textContent = NATY_MESSAGE;
        } else if (profile.key === "hija_favorita") {
            const recordInfo = updateDaughterRecord(score, maxScore);

            if (recordInfo.isPerfect && recordInfo.wasAlreadyPerfect) {
                specialMessage.textContent =
                    `🛡️ ¡DEFENDIENDO EL CAMPEONATO (${maxScore}/${maxScore})! Volviste a clavar puntaje perfecto y retenés tu corona en el TOP GLOBAL. Nadie te saca el trono, hijita.\n\n` +
                    HIJA_FAVORITA_MESSAGE;
                recordStatus.textContent = `Récord histórico defendido: ${recordInfo.perfectCount} veces con ${maxScore}/${maxScore} (Mejor marca: ${recordInfo.bestScore}/${maxScore}).`;
                recordStatus.classList.remove("hidden");
            } else if (recordInfo.isPerfect) {
                specialMessage.textContent = HIJA_FAVORITA_MESSAGE;
                recordStatus.textContent = `¡Nuevo récord histórico! Primera vez logrando ${maxScore}/${maxScore} en el TOP GLOBAL.`;
                recordStatus.classList.remove("hidden");
            } else {
                specialMessage.textContent = HIJA_FAVORITA_MESSAGE;
                recordStatus.textContent = `Récord histórico guardado: ${recordInfo.bestScore}/${maxScore} pts (Veces con ${maxScore}/${maxScore}: ${recordInfo.perfectCount}).`;
                recordStatus.classList.remove("hidden");
            }
        }
    } else {
        specialBox.classList.add("hidden");
    }

    cardEl.style.borderColor = reward.accent;
    cardEl.style.boxShadow = `0 22px 58px ${reward.accent}26`;
    questionCounter.textContent = "¡Completada!";
