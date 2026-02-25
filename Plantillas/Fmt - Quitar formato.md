<%*
let texto = tp.file.selection();
let limpio = texto.trim();
let previo;

const patronSpanFormato = /^<span\s+class="txt-[^"]+">([\s\S]*)<\/span>$/;

do {
  previo = limpio;
  limpio = limpio.replace(patronSpanFormato, "$1").trim();
} while (limpio !== previo);

tR = limpio;
%>
