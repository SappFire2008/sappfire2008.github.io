<!DOCTYPE html>
<html lang="ru">
<head>
<meta charset="utf-8">
<meta name="viewport" content="width=device-width, initial-scale=1">
<title>Конструктор эффектов Fantasy Grounds Classic (3.5E / PFRPG)</title>
<style>
:root{--bg:#f4f5f7;--card:#fff;--line:#d6dae0;--ink:#20242b;--muted:#667085;--accent:#2b5fa8;--ok:#1b7a46;--err:#c02222;--warn:#a86400;--code:#f0f3f8}
*{box-sizing:border-box}
body{margin:0;font:14px/1.45 system-ui,-apple-system,"Segoe UI",Roboto,sans-serif;background:var(--bg);color:var(--ink)}
header{background:#1f2a3a;color:#fff;padding:12px 20px;display:flex;flex-wrap:wrap;gap:10px;align-items:center;justify-content:space-between}
header h1{margin:0;font-size:17px;font-weight:600}
header small{color:#b7c4d6}
.wrap{display:grid;grid-template-columns:minmax(0,1.35fr) minmax(340px,.85fr);gap:14px;padding:14px;max-width:1600px;margin:auto}
@media(max-width:1050px){.wrap{grid-template-columns:1fr}}
.card{background:var(--card);border:1px solid var(--line);border-radius:8px;padding:12px 14px;margin-bottom:12px}
.card h2{margin:0 0 8px;font-size:14px;font-weight:700;display:flex;align-items:center;gap:8px}
.card h2 .badge{font-size:11px;font-weight:500;color:var(--muted);background:var(--code);padding:1px 6px;border-radius:10px}
label{font-size:12px;color:var(--muted);display:block;margin-bottom:3px}
input,select,button{font:inherit}
input[type=text],input[type=number],select{border:1px solid var(--line);border-radius:5px;padding:5px 7px;background:#fff;color:var(--ink);min-width:0}
input:focus,select:focus{outline:2px solid #9ec1ee;outline-offset:0}
button{border:1px solid var(--line);background:#f8f9fb;border-radius:5px;padding:5px 9px;cursor:pointer;color:var(--ink)}
button:hover{background:#e9eef6;border-color:#b7c4d6}
button.primary{background:var(--accent);border-color:var(--accent);color:#fff}
button.primary:hover{background:#234e8c}
button.danger{color:var(--err)}
button.sm{padding:2px 7px;font-size:12px}
.dd{position:relative;min-width:0}
.dd-btn{width:100%;text-align:left;background:#fff;border:1px solid var(--line);border-radius:5px;padding:5px 22px 5px 7px;cursor:pointer;position:relative;white-space:nowrap;overflow:hidden;text-overflow:ellipsis;color:var(--ink)}
.dd-btn::after{content:'▾';position:absolute;right:7px;top:50%;transform:translateY(-50%);color:var(--muted);font-size:11px}
.dd-menu{display:none;position:absolute;z-index:50;left:0;right:0;min-width:100%;max-height:260px;overflow:auto;background:#fff;border:1px solid #b7c4d6;border-radius:5px;box-shadow:0 6px 18px rgba(0,0,0,.14);margin-top:2px}
.dd.open .dd-menu{display:block}
.dd-group{font-size:10px;font-weight:700;color:var(--muted);background:var(--code);padding:3px 8px;position:sticky;top:0;z-index:1}
.dd-opt{padding:4px 8px;cursor:pointer;font-size:13px;white-space:nowrap}
.dd-opt:hover,.dd-opt.sel{background:#e7f0fc;color:var(--accent)}
.row{display:flex;gap:8px;flex-wrap:wrap;align-items:flex-end}
.grid{display:grid;gap:8px}
.g6{grid-template-columns:repeat(6,minmax(0,1fr))}
.g4{grid-template-columns:repeat(4,minmax(0,1fr))}
.g3{grid-template-columns:repeat(3,minmax(0,1fr))}
.g2{grid-template-columns:repeat(2,minmax(0,1fr))}
@media(max-width:700px){.g6,.g4,.g3{grid-template-columns:repeat(2,minmax(0,1fr))}}
.output{background:#182230;color:#eaf0f8;border-radius:6px;padding:10px 12px;font-family:ui-monospace,Consolas,monospace;font-size:14px;word-break:break-word;min-height:40px}
.output .tok{color:#9fd3ff}
.output .bad{color:#ff9b9b}
.output .off{color:#8a95a6;text-decoration:line-through}
.sub{font-size:12px;color:var(--muted);margin-top:6px}
.component{border:1px solid #a9d5b8;border-left:3px solid var(--ok);border-radius:6px;padding:8px 10px;margin-bottom:8px;background:#f4fbf6}
.component.state-warn{border-color:#e5c46a;border-left-color:#c48a00;background:#fffaf0}
.component.state-error{border-color:#e2a0a0;border-left-color:var(--err);background:#fff4f4}
.component .head{display:flex;gap:8px;align-items:center;margin-bottom:6px;flex-wrap:wrap}
.component .head b{font-family:ui-monospace,Consolas,monospace;color:var(--accent)}
.component .fields{display:grid;grid-template-columns:minmax(130px,.8fr) minmax(140px,1fr) minmax(160px,1.3fr) auto;gap:8px;align-items:end}
.component .fields label{white-space:nowrap;overflow:hidden;text-overflow:ellipsis}
@media(max-width:700px){
  .component .fields{grid-template-columns:1fr 1fr}
  .component .fields > .cell-notes{grid-row:auto;grid-column:auto}
}
.cell-notes{font-size:11px;line-height:1.35;padding-top:3px}
.field-msg{color:var(--err)}
.field-msg.warn{color:var(--warn)}
.stepper{display:flex;align-items:center;gap:3px}
.stepper input{width:100%;text-align:center;font-family:ui-monospace,Consolas,monospace}
.stepper button{width:26px;flex:none;padding:4px 0;text-align:center;font-weight:700}
.msg{font-size:12px;margin-top:5px}
.msg.err{color:var(--err)}
.msg.ok{color:var(--ok)}
.msg.warn{color:var(--warn)}
.cond-badge{font-size:11px;padding:1px 7px;border-radius:10px;font-weight:600;display:none}
.cond-badge.ok{display:inline-block;background:#d7f0e0;color:#14663a}
.cond-badge.no,.cond-badge.warn,.cond-badge.unknown{display:inline-block;background:#fbeec6;color:#996000}
.condres{min-height:14px}
.condres.ok{color:var(--ok)}.condres.no,.condres.unknown{color:var(--warn)}
.chips{display:flex;flex-wrap:wrap;gap:4px;margin-top:6px;align-items:center}
.chip{font-size:11px;background:var(--code);border:1px solid #e1e6ee;border-radius:10px;padding:1px 7px;color:#42536a;cursor:pointer;line-height:1.5}
.chip:hover{background:#dfe9f7;border-color:#a8c4e8}
.chip.active{background:var(--accent);border-color:var(--accent);color:#fff;font-weight:600}
.chips .hint{margin-right:4px}
.ref-tools{display:flex;gap:8px;flex-wrap:wrap;margin-bottom:8px}
.ref-tools input{flex:1 1 160px}
.ref-list{max-height:68vh;overflow:auto;border:1px solid var(--line);border-radius:6px}
.ref-item{padding:7px 10px;border-bottom:1px solid #eceff3;display:flex;gap:8px;align-items:flex-start}
.ref-item:last-child{border-bottom:0}
.ref-item:hover{background:#f6f9fd}
.ref-item .rt{flex:1;min-width:0}
.ref-item .tag{font-family:ui-monospace,Consolas,monospace;font-weight:700;color:var(--accent)}
.ref-item .cat{font-size:10px;color:var(--muted);background:var(--code);border-radius:8px;padding:0 5px;margin-left:5px}
.ref-item .d{font-size:12px;color:#3f4a59}
.ref-item .syn{font-size:11px;color:var(--muted);font-family:ui-monospace,Consolas,monospace}
.ref-item button{flex:none}
.condbox{max-height:150px;overflow:auto;border:1px solid var(--line);border-radius:5px;padding:6px;display:flex;flex-wrap:wrap;gap:4px 10px;background:#fff}
.condbox label{display:inline-flex;gap:4px;align-items:center;margin:0;font-size:11px;color:var(--ink);cursor:pointer}
details summary{cursor:pointer;font-weight:600;font-size:12px;color:var(--accent);margin:4px 0}
.hint{font-size:11px;color:var(--muted)}
.empty{color:var(--muted);font-size:12px;padding:8px 0}
.tooltip{position:fixed;z-index:9999;max-width:360px;background:#1f2a3a;color:#eaf0f8;border:1px solid #384b64;border-radius:6px;padding:8px 10px;font-size:12px;line-height:1.45;box-shadow:0 6px 20px rgba(0,0,0,.28);pointer-events:none;display:none}
.tooltip .tcat{display:block;font-size:10px;letter-spacing:.03em;color:#a8bcd6;text-transform:uppercase;margin-bottom:3px}
.tooltip .tcode{font-family:ui-monospace,Consolas,monospace;color:#9fd3ff;font-weight:700}
.actor-panel{border:1px solid #c7d8ea;border-radius:7px;padding:10px 12px;background:#f9fbff}
.actor-panel.target{border-color:#c2dccb;background:#f6fbf7}
.actor-panel h3{margin:0 0 8px;font-size:13px;font-weight:700;color:var(--accent);padding-bottom:6px;border-bottom:2px solid #c7d8ea}
.actor-panel.target h3{color:#1b7a46;border-bottom-color:#c2dccb}
#actors{gap:14px}
.hint-block{font-size:11px;color:var(--muted);margin-top:4px}
</style>
</head>
<body>
<header>
  <h1>Конструктор строки эффектов · Fantasy Grounds Classic</h1>
  <small>Парсер 3.5E / PFRPG (rulesets 2021) · все теги из исходников</small>
</header>

<div class="wrap">
<div>

  <div class="card">
    <h2>Итоговая строка эффекта <span class="badge">копируется в CT / EFFECT</span></h2>
    <div class="output" id="output">—</div>
    <div class="row" style="margin-top:8px">
      <button class="primary" id="copyBtn">Скопировать</button>
      <button id="addSampleBtn">Пример: «Благословение»</button>
      <span class="hint" id="statusLine"></span>
    </div>
    <div class="sub" id="evalLine"></div>
    <div class="sub" id="metaLine"></div>
  </div>

  <div class="card">
    <h2>Параметры эффекта</h2>
    <div class="row">
      <div><label>Длительность (поле CT, раунды)</label><input type="number" id="duration" value="1" min="0" max="999" style="width:90px"><div class="hint-block">Отдельное поле эффекта, не входит в подпись</div></div>
      <div><label>Единицы [UNITS]</label><select id="units">
        <option value="RND">RND (раунды)</option>
        <option value="MIN">MIN (×10 раундов)</option>
        <option value="HR">HR (не тикает)</option>
        <option value="DAY">DAY (не тикает)</option>
      </select></div>
      <div><label>Автоснятие</label><select id="applyMode">
        <option value="">Нет</option>
        <option value="ACTION">[ACTION] после действия</option>
        <option value="ROLL">[ROLL] после одного броска</option>
        <option value="SINGLE">[SINGLE] по компоненту</option>
      </select></div>
      <label style="display:inline-flex;gap:5px;align-items:center;margin:0 0 4px"><input type="checkbox" id="selfTag"> [SELF]</label>
    </div>
  </div>

  <div class="card">
    <h2>Компоненты эффекта <span class="badge" id="compCount">0</span></h2>
    <div class="row" style="margin-bottom:10px">
      <div style="flex:1 1 180px"><label>Поиск тега для добавления</label><input type="text" id="pickSearch" placeholder="ATK, AC, урон, иммунитет…"></div>
      <div style="flex:1 1 220px"><label>Выберите эффект</label><select id="pickTag" style="width:100%"></select></div>
      <button class="primary" id="addCompBtn">＋ Добавить</button>
    </div>
    <div id="components"></div>
  </div>

  <div class="card">
    <h2>Характеристики персонажа и цели <span class="badge">[STR]/[BAB]/[LVL] · IF → персонаж · IFT → цель</span></h2>
    <div class="grid g2" id="actors"></div>
  </div>

</div>

<div>
  <div class="card" style="position:sticky;top:10px">
    <h2>Справочник тегов <span class="badge" id="refCount"></span></h2>
    <div class="ref-tools">
      <input type="text" id="refSearch" placeholder="Поиск по названию, описанию или типу…">
      <select id="refCat"><option value="">Все типы</option></select>
    </div>
    <div class="ref-list" id="refList"></div>
    <div class="hint" style="margin-top:6px">Нажмите «＋» у строки справочника, чтобы добавить компонент в конструктор.</div>
  </div>
</div>
</div>
<div id="tooltip" class="tooltip"></div>

<script>
'use strict';
const BONUS = ['alchemical','armor','circumstance','competence','deflection','dodge','enhancement','insight','luck','morale','natural','profane','racial','resistance','sacred','shield','size','trait'];
const DMG = ['acid','cold','electricity','fire','sonic','force','positive','negative','adamantine','bludgeoning','cold iron','epic','magic','piercing','silver','slashing','chaotic','evil','good','lawful','nonlethal','spell','critical','precision','all'];
const IMMUNE = ['acid','cold','electricity','fire','sonic','force','positive','negative','nonlethal','critical','poison','sleep','paralysis','petrification','charm','fear','disease','mind-affecting','all'];
const RANGE = ['melee','ranged','opportunity'];
const SAVES = ['fortitude','reflex','will'];
const ABILS = ['strength','dexterity','constitution','intelligence','wisdom','charisma'];
const SKILLS = ['Acrobatics','Appraise','Bluff','Climb','Craft','Diplomacy','Disable Device','Disguise','Escape Artist','Fly','Handle Animal','Heal','Intimidate','Knowledge','Linguistics','Perception','Perform','Profession','Ride','Sense Motive','Sleight of Hand','Spellcraft','Stealth','Survival','Swim','Use Magic Device','Search','Spot','Listen','Hide','Move Silently','Balance','Tumble','Jump','Decipher Script'];
const CONNS = ['and','or'];
const HEALTH = ['healthy','bloodied','wounded'];
const CONDITIONS = ['blinded','climbing','confused','cowering','dazed','dazzled','deafened','entangled','exhausted','fascinated','fatigued','flat-footed','frightened','grappled','helpless','incorporeal','invisible','kneeling','nauseated','panicked','paralyzed','petrified','pinned','prone','rebuked','running','shaken','sickened','sitting','slowed','squeezing','stable','stunned','turned','unconscious'];
const CREATURE_TYPES = ['aberration','animal','construct','dragon','fey','humanoid','magical beast','monstrous humanoid','ooze','outsider','plant','undead','vermin'];
const SIZES = ['fine','diminutive','tiny','small','medium','large','huge','gargantuan','colossal','f','d','t','s','m','l','h','g','c'];
const ALIGNS = ['lg','ln','le','ng','n','ne','cg','cn','ce','lawful','chaotic','good','evil'];
// Только условия из DataCommon.conditions + статусы здоровья: именно их проверяет checkConditional в FG
const ALL_CONDITIONS = [...new Set([...CONDITIONS,...HEALTH])].sort();
const TOKEN_RE = /\[([+-]?)([HTQ\d]?)([A-Z]{2,3})\]/g;

const CATS = ['Модификаторы бросков','Защита от урона','Ситуативные эффекты','Управление','Состояния (условия / иконки)'];
const TAGS = [];
function add(cat,tag,name,desc,opt){TAGS.push(Object.assign({cat,tag,name,desc,value:'num',allow:[],syntax:tag+': N'},opt||{}));}

// --- Модификаторы бросков
add('Модификаторы бросков','ATK','Бросок атаки','Бонус/штраф к броску атаки. Фильтры дистанции и тип бонуса.',{allow:[...RANGE,...BONUS],syntax:'ATK: 2 [melee|ranged|opportunity] [тип бонуса]'});
add('Модификаторы бросков','CMB','Захват (CMB)','Добавляется к ATK при броске захвата / CMB (PFRPG).',{allow:[...RANGE,...BONUS],syntax:'CMB: 2 [melee] [тип бонуса]'});
add('Модификаторы бросков','CC','Подтверждение крита','Бонус к броску подтверждения критического удара.',{allow:BONUS,syntax:'CC: 2'});
add('Модификаторы бросков','AC','Класс брони (AC)','Бонус к КД против атак. dodge и size стакаются; armor/shield/natural/deflection дают только превышение над уже имеющимся бонусом. При касательной атаке игнорируются armor/shield/natural, при флэтфуледе — dodge.',{allow:[...RANGE,...BONUS],syntax:'AC: 2 dodge'});
add('Модификаторы бросков','CMD','Защита от захвата (CMD)','Добавляется к защите при захвате / CMB (PFRPG).',{allow:[...RANGE,...BONUS],syntax:'CMD: 2'});
add('Модификаторы бросков','DMG','Урон оружием','Дополнительные кубики/модификатор урона. «critical» — только при крите, «precision» — не умножается при крите; остальные слова задают тип урона.',{allow:DMG,syntax:'DMG: 1d6 fire | DMG: 2 precision | DMG: +1d4 critical'});
add('Модификаторы бросков','DMGS','Урон заклинанием','То же, но для урона заклинаний (spdamage).',{allow:DMG,syntax:'DMGS: 1d6 cold'});
add('Модификаторы бросков','DMGTYPE','Тип урона (оружие)','Добавляет указанные типы урона ко всем компонентам урона оружия.',{value:'typeOnly',allow:DMG,syntax:'DMGTYPE: silver | DMGTYPE: good, magic'});
add('Модификаторы бросков','DMGSTYPE','Тип урона (заклинание)','Добавляет типы урона к компонентам урона заклинания.',{value:'typeOnly',allow:DMG,syntax:'DMGSTYPE: cold'});
add('Модификаторы бросков','HEAL','Лечение','Бонус к броскам лечения.',{allow:BONUS,syntax:'HEAL: 2 | HEAL: 1d4'});
add('Модификаторы бросков','INIT','Инициатива','Бонус к броску инициативы.',{allow:BONUS,syntax:'INIT: 2'});
add('Модификаторы бросков','SAVE','Спасброски','Бонус к спасброскам; фильтр fortitude / reflex / will, тип бонуса. dodge стакается (если не Flat-footed), остальные типы не стакаются.',{allow:[...SAVES,...BONUS],syntax:'SAVE: 2 fortitude | SAVE: 1 resistance reflex'});
add('Модификаторы бросков','SKILL','Навыки','Бонус к проверкам навыков; фильтр — имя навыка.',{allow:[...SKILLS,...BONUS],syntax:'SKILL: 5 Stealth | SKILL: 2 Knowledge'});
add('Модификаторы бросков','ABIL','Проверки характеристик','Бонус к проверкам характеристик и стабилизации; фильтр — имя характеристики.',{allow:[...ABILS,...BONUS],syntax:'ABIL: 2 strength'});
for(const a of ['STR','DEX','CON','INT','WIS','CHA']) add('Модификаторы бросков',a,'Характеристика '+a,'Изменяет эффективное значение характеристики: в модификатор идёт половина числа. Через него влияет на атаки, AC, спасброски, навыки, инициативу и т.д.',{min:-99,max:99,allow:BONUS,syntax:a+': +4  (→ +2 к модификатору)'});
add('Модификаторы бросков','NLVL','Отрицательные уровни','Вычитается из атак, CMB, спасбросков, навыков, проверок характеристик, CLC и защиты от захвата.',{min:0,max:99,allow:[],syntax:'NLVL: 1'});
add('Модификаторы бросков','CLC','Уровень заклинателя','Бонус к проверке уровня заклинателя (caster level check).',{allow:BONUS,syntax:'CLC: 2'});
add('Модификаторы бросков','FORT','Спасбросок Стойкости (иконка)','В этом наборе правил тег используется только для значка на токене; для реального бонуса пишите SAVE: N fortitude.',{value:'flag',allow:[],syntax:'SAVE: 2 fortitude'});
add('Модификаторы бросков','REF','Спасбросок Рефлекса (иконка)','Только значок на токене; для бонуса используйте SAVE: N reflex.',{value:'flag',allow:[],syntax:'SAVE: 2 reflex'});
add('Модификаторы бросков','WILL','Спасбросок Воли (иконка)','Только значок на токене; для бонуса используйте SAVE: N will.',{value:'flag',allow:[],syntax:'SAVE: 2 will'});

// --- Защита от урона
add('Защита от урона','IMMUNE','Иммунитет','Полное игнорирование урона указанного типа (all — ко всему). Тип из immunetypes.',{value:'optNum',min:0,max:99,allow:IMMUNE,syntax:'IMMUNE: fire | IMMUNE: all | IMMUNE: critical'});
add('Защита от урона','RESIST','Сопротивление','Вычитает до N урона указанного типа за один источник (all — ко всем).',{min:0,max:999,allow:[...DMG],syntax:'RESIST: 5 fire | RESIST: 3 all'});
add('Защита от урона','VULN','Уязвимость','Без числа удваивает урон (+floor(урон/2)); с числом добавляет фиксированный бонус. Один раз на тип за удар.',{value:'optNum',min:0,max:999,allow:[...DMG],syntax:'VULN: fire | VULN: 5 cold'});
add('Защита от урона','DR','Снижение урона','Число до «/», после — типы, которые обходят DR (and/or, «-» или all = не обходится). Не действует на энергетический урон.',{min:0,max:999,allow:[...DMG,'-',...CONNS],syntax:'DR: 5/silver | DR: 10/magic and good | DR: 5/-'});
add('Защита от урона','REGEN','Регенерация','PFRPG: урон указанного типа отключает регенерацию на ход; 3.5E: несовпадающий урон становится нонлеталом. Также в начале хода лечит нонлетал.',{min:0,max:999,allow:[...DMG,...CONNS],syntax:'REGEN: 5 fire or acid'});
add('Защита от урона','FHEAL','Быстрое исцеление','В начале хода лечит N, если есть раны или нонлетал и цель не мертва.',{min:0,max:999,allow:[],syntax:'FHEAL: 3'});
add('Защита от урона','DMGO','Периодический урон','В начале хода носителя бросает урон (кубики/число), остаток задаёт тип урона.',{allow:DMG,syntax:'DMGO: 1d6 acid | DMGO: 3 fire'});
add('Защита от урона','Incorporeal','Бестелесность','PFRPG: иммунитет к немагическому урону, 50% магического, игнорирует force; 3.5E: 50% промаха по немагическим атакам и 50% урона.',{value:'flag',syntax:'Incorporeal'});

// --- Ситуативные эффекты
const SIT = [
['CA','Combat Advantage (для атакующего)','Цель защитника теряет Ловкость к AC и dodge-бонусы (флэтфулед).'],
['GRANTCA','Даёт Combat Advantage','Защитник «подарил» флэтфулед атакующему.'],
['Invisible','Невидимость','Атакующему +2 к атаке и CA; защитнику −2 к AC, CA и 50% miss chance.'],
['Blinded','Ослеплён','Атакующему пометка [BLINDED]; защитнику −2 к AC, CA, 50% miss chance; −4 к STR/DEX и Perception.'],
['Dazzled','Ослеплён вспышкой','−1 к атаке; −1 к Spot/Search/Perception.'],
['Entangled','Опутан','−2 к атаке; −4 к Dex.'],
['Slowed','Замедлен','−1 к атаке; −1 к AC; −1 к Reflex.'],
['Frightened','Испуган','−2 к атаке, спасброскам, навыкам и проверкам характеристик.'],
['Panicked','В панике','−2 к атаке, спасброскам, навыкам и проверкам характеристик.'],
['Shaken','Напуган','−2 к атаке, спасброскам, навыкам и проверкам характеристик.'],
['Sickened','Тошнота','−2 к атаке, урону (не заклинаниям), спасброскам, навыкам и проверкам характеристик.'],
['Fascinated','Очарован','−4 к Spot/Listen/Perception.'],
['Deafened','Глух','−4 к инициативе.'],
['Exhausted','Истощён','−6 к STR и DEX (→ −3 к модификатору).'],
['Fatigued','Утомлён','−2 к STR и DEX (→ −1 к модификатору).'],
['Flat-footed','Застигнут врасплох','Теряет Ловкость к AC и dodge-бонусы; спасброски помечаются [FF].'],
['Flatfooted','Застигнут врасплох (алиас)','Алиас для Flat-footed: те же модификаторы.'],
['Climbing','Лезет','Даёт Combat Advantage защитнику.'],
['Running','Бежит','Даёт Combat Advantage защитнику.'],
['Cowering','Страхует','Защитнику −2 к AC и Combat Advantage.'],
['Rebuked','Отвергнут','Защитнику −2 к AC и Combat Advantage.'],
['Pinned','Прижат','Атакующему −2 к атаке; защитнику CA и −4 к AC (в 3.5E — если атакующий не Grappled).'],
['Grappled','Схвачен','Атакующему −2 к атаке; в 3.5E — CA защитнику, в PFRPG −4 к Dex.'],
['Helpless','Беспомощён','−4 к AC против ближних, обнуление Ловкости, CA.'],
['Paralyzed','Парализован','−4 к AC против ближних, обнуление Ловкости, CA.'],
['Petrified','Окаменел','−4 к AC против ближних, обнуление Ловкости, CA.'],
['Unconscious','Без сознания','−4 к AC против ближних, обнуление Ловкости, CA.'],
['Kneeling','На коленях','−2 к AC против ближних, +2 против дальних.'],
['Sitting','Сидит','−2 к AC против ближних, +2 против дальних.'],
['Prone','Лежит','−4 к ближней атаке; −4 к AC против ближних, +4 против дальних.'],
['Squeezing','Пробирается','−4 к атаке и −4 к AC.'],
['Stunned','Оглушён','−2 к AC, −4 к захвату, CA.'],
['SCOVER','Полное укрытие','+8 к AC против атак.'],
['COVER','Укрытие','+4 к AC против атак.'],
['PCOVER','Частичное укрытие','+2 к AC против атак.'],
['TCONC','Полная скрытность','50% шанс промаха у атакующего.'],
['CONC','Скрытность','20% шанс промаха у атакующего.'],
['Stable','Стабилизация','Отключает автоматический бросок стабилизации при 0 HP.'],
['Evasion','Уклонение','При провале Ref против area/energy урон уменьшается вдвое.'],
['Improved Evasion','Улучшенное уклонение','При провале Ref — половина урона, при успехе — ничего.'],
];
for(const [t,n,d] of SIT) add('Ситуативные эффекты',t,n,d,{value:'flag',syntax:t});

// --- Управление
add('Управление','IF','Условие на носителе','Проверяет персонажа-носителя: если условие ложно, все компоненты справа до следующего IF/IFT игнорируются. Условия: состояния, healthy/bloodied/wounded, align(), size(), type(), custom().',{value:'cond',syntax:'IF: bloodied; ATK: 2'});
add('Управление','IFT','Условие на цели','Проверяет цель (rFilterActor); если цели нет или условие ложно, компоненты справа не применяются; делает эффект адресным.',{value:'cond',syntax:'IFT: type(undead); DMG: 1d6'});

// --- Прочие состояния из DataCommon.conditions (без дубликатов)
const SITSET = new Set(SIT.map(x=>x[0].toLowerCase()));
for(const c of CONDITIONS){
  if(SITSET.has(c) || SITSET.has('flat-footed') && c==='flat-footed') continue;
  const hasOther = TAGS.some(t=>t.tag.toLowerCase()===c);
  if(hasOther) continue;
  add('Состояния (условия / иконки)',c[0].toUpperCase()+c.slice(1),'Состояние: '+c,'Состояние из DataCommon.conditions: используется в IF/IFT и для значка на токене; само по себе числовых модификаторов не задаёт.',{value:'flag',syntax:c});
}

const TAGMAP = Object.fromEntries(TAGS.map(t=>[t.tag,t]));
const CAT_ORDER = CATS;

// ---------- Состояние приложения ----------
let comps = [];
let uidSeq = 1;
const activeFieldByUid = {};
const DEFAULT_ACTOR = {str:0,dex:0,con:0,int:0,wis:0,cha:0,bab:0,lvl:1,cl:1,wounds:0,type:'humanoid',size:'medium',align:'n',conditions:[],custom:[]};
const actors = {actor:{...DEFAULT_ACTOR,conditions:[],custom:[]},target:{...DEFAULT_ACTOR,conditions:[],custom:[]}};

const $ = id => document.getElementById(id);
const esc = s => String(s).replace(/[&<>"']/g, c=>({'&':'&amp;','<':'&lt;','>':'&gt;','"':'&quot;',"'":'&#39;'}[c]));

function closeAllDD(except){
  document.querySelectorAll('.dd.open').forEach(d=>{if(d!==except)d.classList.remove('open');});
}
function syncDropdown(sel){
  const wrap=sel._dd;if(!wrap)return;
  wrap.querySelector('.dd-btn').textContent=(sel.options[sel.selectedIndex]||{}).text||'—';
  let html='',lastGroup=null;
  for(const o of sel.options){
    const g=o.parentElement&&o.parentElement.label;
    if(g!==lastGroup){if(g)html+='<div class="dd-group">'+esc(g)+'</div>';lastGroup=g;}
    html+='<div class="dd-opt'+(o.selected?' sel':'')+'" data-val="'+esc(o.value)+'">'+esc(o.text)+'</div>';
  }
  wrap.querySelector('.dd-menu').innerHTML=html;
}
function attachDropdown(sel){
  if(sel._dd){syncDropdown(sel);return;}
  sel.style.display='none';
  const wrap=document.createElement('div');wrap.className='dd';
  wrap.innerHTML='<button type="button" class="dd-btn"></button><div class="dd-menu"></div>';
  sel.insertAdjacentElement('afterend',wrap);
  sel._dd=wrap;
  wrap.querySelector('.dd-btn').addEventListener('click',()=>{
    const willOpen=!wrap.classList.contains('open');
    closeAllDD(wrap);
    wrap.classList.toggle('open',willOpen);
  });
  wrap.querySelector('.dd-menu').addEventListener('click',e=>{
    const opt=e.target.closest('.dd-opt');if(!opt)return;
    sel.value=opt.dataset.val;
    syncDropdown(sel);
    sel.dispatchEvent(new Event('input',{bubbles:true}));
    wrap.classList.remove('open');
  });
  syncDropdown(sel);
}
function initDropdowns(root){(root||document).querySelectorAll('select').forEach(attachDropdown);}
document.addEventListener('click',e=>{if(!e.target.closest('.dd'))closeAllDD(null);});
document.addEventListener('keydown',e=>{if(e.key==='Escape')closeAllDD(null);});

function init(){
  buildActorPanels();
  buildPickSelect();
  buildRefCategories();
  renderRef();
  initDropdowns(document);
  renderComps();
  $('addCompBtn').onclick = ()=>addComp($('pickTag').value);
  $('pickSearch').oninput = buildPickSelect;
  $('refSearch').oninput = renderRef;
  $('refCat').onchange = renderRef;
  $('copyBtn').onclick = ()=>{
    const s = buildString().raw;
    if(!s){return;}
    if(navigator.clipboard){navigator.clipboard.writeText(s).then(()=>flash('Скопировано'));}
    else {const ta=document.createElement('textarea');ta.value=s;document.body.appendChild(ta);ta.select();document.execCommand('copy');ta.remove();flash('Скопировано');}
  };
  $('addSampleBtn').onclick = loadSample;
  const cbox=$('components');
  cbox.addEventListener('focusin',e=>{
    const inp=e.target.closest('[data-field]');if(!inp)return;
    const f=inp.dataset.field;
    if(['value','filter','condVal'].includes(f)){activeFieldByUid[inp.dataset.uid]=f;renderChips(inp.dataset.uid);}
  });
  cbox.addEventListener('click',e=>{
    const b=e.target.closest('[data-toggle-uid]');if(!b)return;
    const c=comps.find(x=>x.uid===+b.dataset.toggleUid);if(!c)return;
    const f=b.dataset.toggleField;
    toggleChipWord(c,f,b.dataset.word);
    const inp=cbox.querySelector(`[data-field="${f}"][data-uid="${c.uid}"]`);
    if(inp)inp.value=c[f];
    updateLive();
  });
  let tipTimer=null,lastTipTarget=null,mx=0,my=0;
  const tipEl=$('tooltip');
  const placeTip=()=>{
    const w=tipEl.offsetWidth,h=tipEl.offsetHeight;
    let left=Math.min(mx+14,window.innerWidth-w-10);
    let top=my+16;
    if(top+h>window.innerHeight-10)top=Math.max(8,my-h-12);
    tipEl.style.left=Math.max(8,left)+'px';tipEl.style.top=top+'px';
  };
  const hideTip=()=>{clearTimeout(tipTimer);tipTimer=null;lastTipTarget=null;tipEl.style.display='none';};
  document.addEventListener('mouseover',e=>{
    const t=e.target.closest('[data-tip]');
    if(t===lastTipTarget)return;
    hideTip();
    if(!t)return;
    lastTipTarget=t;mx=e.clientX;my=e.clientY;
    tipTimer=setTimeout(()=>{tipEl.innerHTML=t.dataset.tip;tipEl.style.display='block';placeTip();},400);
  });
  document.addEventListener('mousemove',e=>{
    mx=e.clientX;my=e.clientY;
    if(tipEl.style.display==='block')placeTip();
  });
  document.addEventListener('mouseout',e=>{
    const t=e.target.closest('[data-tip]');
    if(t && !t.contains(e.relatedTarget))hideTip();
  });
  ['duration','units','applyMode','selfTag'].forEach(id=>$(id).addEventListener('input',renderComps));
  loadSample();
}
function flash(t){const el=$('statusLine');el.textContent=t;setTimeout(()=>{if(el.textContent===t)el.textContent='';},1800);}

function buildActorPanels(){
  const box=$('actors');box.innerHTML='';
  for(const key of ['actor','target']){
    const a=actors[key];
    const title = key==='actor' ? 'Персонаж (источник эффекта)' : 'Цель (для IFT и проверок)';
    const div=document.createElement('div');
    div.className='actor-panel'+(key==='target'?' target':'');
    div.innerHTML=`<h3>${title}</h3>
      <div class="grid g6" style="margin:6px 0">
        ${['str','dex','con','int','wis','cha'].map(k=>`<div><label>Мод. ${k.toUpperCase()}</label><input type="number" data-a="${key}" data-f="${k}" value="${a[k]}" style="width:100%"></div>`).join('')}
      </div>
      <div class="grid g4" style="margin-bottom:6px">
        <div><label>BAB</label><input type="number" data-a="${key}" data-f="bab" value="${a.bab}" style="width:100%"></div>
        <div><label>Уровень (LVL)</label><input type="number" data-a="${key}" data-f="lvl" value="${a.lvl}" style="width:100%"></div>
        <div><label>CL</label><input type="number" data-a="${key}" data-f="cl" value="${a.cl}" style="width:100%"></div>
        <div><label>Раны, %</label><input type="number" data-a="${key}" data-f="wounds" min="0" max="100" value="${a.wounds}" style="width:100%"></div>
      </div>
      <div class="grid g3" style="margin-bottom:6px">
        <div><label>Тип существа (type)</label><input type="text" data-a="${key}" data-f="type" value="${a.type}" style="width:100%" placeholder="humanoid, undead…"></div>
        <div><label>Размер (size)</label><input type="text" data-a="${key}" data-f="size" value="${a.size}" style="width:100%" placeholder="medium, large…"></div>
        <div><label>Мировоззрение (align)</label><input type="text" data-a="${key}" data-f="align" value="${a.align}" style="width:100%" placeholder="n, ce, lg…"></div>
      </div>
      <label>Состояния (для IF / IFT)</label>
      <div class="condbox">${ALL_CONDITIONS.map(c=>`<label><input type="checkbox" data-a="${key}" data-cond="${esc(c)}" ${a.conditions.includes(c.toLowerCase())?'checked':''}> ${esc(c)}</label>`).join('')}</div>
      <label style="margin-top:6px">Свои эффекты на акторе для custom(...) через запятую (напр. Improved Evasion, Studied Target)</label>
      <input type="text" data-a="${key}" data-custom="1" value="${esc(a.custom.join(', '))}" placeholder="Improved Evasion, Studied Target" style="width:100%">
    `;
    box.appendChild(div);
  }
  box.querySelectorAll('input').forEach(inp=>inp.addEventListener('input',()=>{
    const k=inp.dataset.a;
    if(inp.dataset.cond){
      const c=inp.dataset.cond.toLowerCase();
      if(inp.checked){if(!actors[k].conditions.includes(c))actors[k].conditions.push(c);}
      else actors[k].conditions=actors[k].conditions.filter(x=>x!==c);
    } else if(inp.dataset.custom){
      actors[k].custom=inp.value.split(',').map(s=>s.trim().toLowerCase()).filter(Boolean);
    } else {
      const f=inp.dataset.f;
      actors[k][f]= (inp.type==='number') ? (parseFloat(inp.value)||0) : inp.value;
    }
    renderComps();
  }));
}

function buildPickSelect(){
  const q=($('pickSearch').value||'').trim().toLowerCase();
  const sel=$('pickTag');const cur=sel.value;
  const list=TAGS.filter(t=>!q || (t.tag+' '+t.name+' '+t.desc+' '+t.cat).toLowerCase().includes(q));
  sel.innerHTML=CAT_ORDER.map(cat=>{
    const items=list.filter(t=>t.cat===cat);
    return items.length?`<optgroup label="${esc(cat)}">`+items.map(t=>`<option value="${esc(t.tag)}">${esc(t.tag)} — ${esc(t.name)}</option>`).join('')+'</optgroup>':'';
  }).join('');
  if(list.some(t=>t.tag===cur))sel.value=cur;
  if(sel._dd)syncDropdown(sel);
}

function buildRefCategories(){
  const sel=$('refCat');
  sel.innerHTML='<option value="">Все типы</option>'+CAT_ORDER.map(c=>`<option value="${esc(c)}">${esc(c)}</option>`).join('');
  $('refCount').textContent=TAGS.length+' тегов';
}

function renderRef(){
  const q=($('refSearch').value||'').trim().toLowerCase();
  const cat=$('refCat').value;
  const list=TAGS.filter(t=>(!cat||t.cat===cat)&&(!q||(t.tag+' '+t.name+' '+t.desc+' '+t.cat+' '+t.syntax).toLowerCase().includes(q)));
  $('refList').innerHTML=list.length?list.map(t=>`<div class="ref-item">
      <div class="rt"><span class="tag">${esc(t.tag)}</span><span class="cat">${esc(t.cat)}</span>
      <div class="d"><b>${esc(t.name)}</b> — ${esc(t.desc)}</div>
      <div class="syn">${esc(t.syntax)}</div></div>
      <button class="sm" data-add="${esc(t.tag)}" title="Добавить компонент">＋</button>
    </div>`).join(''):'<div class="empty">Ничего не найдено</div>';
  $('refList').querySelectorAll('button[data-add]').forEach(b=>b.onclick=()=>addComp(b.dataset.add));
}

function addComp(tag,opts){
  if(!TAGMAP[tag])return;
  const def=TAGMAP[tag];
  let val = def.value==='flag'||def.value==='typeOnly'||def.value==='cond' ? '' : '2';
  if(tag==='DMGO')val='1d6';
  if(['IMMUNE','VULN','DR','REGEN','RESIST','FHEAL'].includes(tag))val= tag==='DR'?'5':'5';
  comps.push({uid:uidSeq++,tag,value:val,filter:'',condType:'',condVal:opts&&opts.condVal||''});
  renderComps();
}
function stepValue(v,d){
  const s=String(v||'').trim();
  if(/^[+-]?\d+$/.test(s))return String(parseInt(s,10)+d);
  const m=s.match(/^(.*?)([+-])(\d+)$/);
  if(m)return m[1]+((parseInt(m[3],10)+d)>=0?'+':'')+(parseInt(m[3],10)+d);
  if(/^\d*d\d+$/i.test(s))return s+(d>=0?'+':'')+d;
  return String(d);
}

function substTokens(s,actor){
  return s.replace(TOKEN_RE,(full,sign,mod,ab)=>{
    const key=ab.toLowerCase();
    let n = ({str:actor.str,dex:actor.dex,con:actor.con,int:actor.int,wis:actor.wis,cha:actor.cha,bab:actor.bab,lvl:actor.lvl,cl:actor.cl})[key];
    if(n===undefined)return full;
    const half=(v,d)=>v>0?Math.floor(v/d):Math.ceil(v/d);
    if(mod==='H')n=half(n,2);
    else if(mod==='T')n=half(n,3);
    else if(mod==='Q')n=half(n,4);
    else if(/^\d$/.test(mod))n=n*parseInt(mod,10);
    if(sign==='-')n=-n;
    return String(n);
  });
}

function checkOneCondition(cond,who){
  const a=actors[who];
  const s=String(cond||'').trim().toLowerCase();
  if(!s)return true;
  if(s==='healthy')return a.wounds===0;
  if(s==='bloodied')return a.wounds>=50;
  if(s==='wounded')return a.wounds>0;
  const m=s.match(/^(align|size|type|custom)\s*\(([^)]+)\)$/);
  if(m){
    if(m[1]==='custom'){
      const want=m[2].trim().toLowerCase();
      return a.custom.includes(want) || a.conditions.includes(want);
    }
    const field=m[1]==='align'?'align':m[1]==='size'?'size':'type';
    return String(a[field]).toLowerCase()===m[2].trim().toLowerCase();
  }
  if(ALL_CONDITIONS.includes(s))return a.conditions.includes(s);
  // В FG неизвестная строка условия не вызывает ошибку и молча считается выполненной
  return true;
}
function isKnownCondition(cond){
  const s=String(cond||'').trim().toLowerCase();
  return ALL_CONDITIONS.includes(s)||/^(align|size|type|custom)\s*\(([^)]+)\)$/.test(s);
}
// В FG remainder условия режется ТОЛЬКО по запятым (скобки не разрываются)
function splitCommaClauses(s){
  const str=String(s||'');const out=[];let cur='',depth=0;
  for(const ch of str){
    if(ch==='('||ch==='[')depth++;
    else if(ch===')'||ch===']')depth=Math.max(0,depth-1);
    if(ch===','&&depth===0){out.push(cur.trim());cur='';}
    else cur+=ch;
  }
  if(cur.trim())out.push(cur.trim());
  return out;
}
function unknownConds(cond){return splitCommaClauses(cond).filter(t=>!isKnownCondition(t));}
function checkCondition(cond,who){
  for(const p of splitCommaClauses(cond)){
    if(!checkOneCondition(p,who))return false;
  }
  return true;
}

function validateComp(c){
  const def=TAGMAP[c.tag];
  const errs=[],byField={condVal:[],filter:[],value:[]};
  const pushErr=(f,t)=>{errs.push(t);byField[f].push(t);};
  const actor=actors.actor;
  let val=c.value.trim();
  const evalVal=substTokens(val,actor);
  const hasToken=val!==evalVal;

  if(def.value==='num'||def.value==='optNum'){
    if(!val && def.value==='num')pushErr('value','Укажите значение');
    else if(val){
      const ok=/^[+-]?(\d*d\d+([+-]\d+)?|\d+([+-]\d+)*)$/i.test(evalVal);
      if(!ok)pushErr('value','Некорректное значение (число, кубики 1d6+2 или [STR])');
      else {
        const m=evalVal.match(/([+-]?\d+)$/);
        const num= m ? parseInt(m[1],10) : 0;
        if(def.min!==undefined && num<def.min)pushErr('value','Минимум: '+def.min);
        if(def.max!==undefined && num>def.max)pushErr('value','Максимум: '+def.max);
      }
    }
  }
  if(def.value==='typeOnly' && !c.filter.trim())pushErr('filter','Укажите тип урона');

  // Проверка слов фильтра / остатка
  const raw=c.filter.trim();
  const words = raw ? splitTokens(raw.replace(/[\/,;]/g,' ')) : [];
  const allowSet=new Set(def.allow.map(x=>x.toLowerCase()));
  const ignore=new Set(['and','or','all','-']);
  const bad=words.filter(w=>!allowSet.has(w.toLowerCase())&&!ignore.has(w.toLowerCase()));
  if(bad.length)pushErr('filter','Недопустимые слова: '+bad.join(', '));

  // Условие (в FG неизвестные условия молча игнорируются — только предупреждение)
  const warns=[];
  let condResult=true;
  if(c.condType){
    condResult=checkCondition(c.condVal,c.condType==='IFT'?'target':'actor');
    if(!c.condVal.trim())warns.push(`Пустое ${c.condType}: ничего не проверяет, только делает эффект адресным`);
    else {
      const unk=unknownConds(c.condVal);
      if(unk.length)warns.push('Парсер проигнорирует: '+unk.join(', ')+' (для своего эффекта: custom(Имя))');
    }
  }

  // Итоговый текст компонента
  let text=c.tag;
  if(def.value==='num'||def.value==='optNum'){
    if(val)text+=': '+val;
  } else if(def.value==='typeOnly'){
    text+=': '+raw;
  }
  if((def.value==='num'||def.value==='optNum') && raw)text+=(c.tag==='DR'?'/':' ')+raw;
  if(def.value==='flag' && raw && c.tag==='DR')text+=' / '+raw;

  const skipped = !errs.length && condResult===false;
  return {errs,byField,warns,text,evalText:substTokens(text,actor),hasToken,skipped,def};
}

const MULTI_TOKENS=[...new Set([...DMG,...IMMUNE,...BONUS,...ALL_CONDITIONS].filter(x=>/\s/.test(x)))].sort((a,b)=>b.length-a.length);
function splitTokens(s){
  const str=String(s||'').replace(/[\/,;]/g,' ');const out=[];let i=0;
  while(i<str.length){
    while(i<str.length&&/\s/.test(str[i]))i++;
    if(i>=str.length)break;
    const rest=str.slice(i);
    let matched=null;
    for(const m of MULTI_TOKENS){
      if(rest.toLowerCase().startsWith(m.toLowerCase())){
        const after=rest[m.length];
        if(after===undefined||/\s/.test(after)||/[/,;]/.test(after)){matched=m;break;}
      }
    }
    if(matched){out.push(matched);i+=matched.length;continue;}
    let tok='',depth=0;
    while(i<str.length){
      const ch=str[i];
      if(ch==='(')depth++;
      tok+=ch;i++;
      if(ch===')'){depth=Math.max(0,depth-1);if(depth===0)break;}
      else if(/\s/.test(ch)&&depth===0)break;
    }
    tok=tok.trim();
    if(tok)out.push(tok);
  }
  return out;
}
function suggestionsFor(c,field){
  if(field==='condVal'){
    const custom=[...new Set([...actors.actor.custom,...actors.target.custom])].map(x=>'custom('+x+')');
    return [...ALL_CONDITIONS,'align(ce)','size(large)','type(undead)',...custom];
  }
  if(field==='filter')return TAGMAP[c.tag].allow||[];
  if(field==='value')return ['[STR]','[DEX]','[CON]','[HSTR]','[BAB]','[LVL]','[CL]','1d4','1d6','1d8','+2','-2'];
  return [];
}
function chipActive(c,field,word){
  const cur=String(c[field]||'').toLowerCase(),w=word.toLowerCase();
  return field==='value' ? cur.includes(w) : splitTokens(cur).some(t=>t.toLowerCase()===w);
}
const STACK_BONUS=['circumstance','dodge'];
const FILTER_DESC={
  melee:'Ближний бой: влияет на ближние атаки',
  ranged:'Дальний бой: влияет на дальние атаки',
  opportunity:'Атака по возможности',
  fortitude:'Спасбросок Стойкости', reflex:'Спасбросок Рефлекса', will:'Спасбросок Воли',
  and:'И: должны совпасть все перечисленные типы', or:'ИЛИ: достаточно любого одного типа',
  all:'Все типы урона', '-':'Данный DR не обходится никаким типом',
  acid:'Кислотный урон', cold:'Холодный урон', electricity:'Электрический урон', fire:'Огненный урон',
  sonic:'Звуковой урон', force:'Урон силой (затрагивает бестелесных)', positive:'Позитивная энергия', negative:'Негативная энергия',
  adamantine:'Адамантиновое оружие (обходит DR /adamantine)', 'cold iron':'Холодное железо (обходит DR /cold iron)',
  bludgeoning:'Дробящий урон', piercing:'Колющий урон', slashing:'Режущий урон',
  epic:'Эпическое оружие', magic:'Магическое оружие (обходит DR /magic)',
  silver:'Серебряное оружие (обходит DR /silver)', chaotic:'Хаотическое оружие', evil:'Злое оружие', good:'Доброе оружие', lawful:'Законное оружие',
  nonlethal:'Нонлетальный урон', spell:'Урон заклинания', critical:'Применяется только при критическом ударе',
  precision:'Точный урон: не умножается при крите'
};
for(const b of BONUS)FILTER_DESC[b]=STACK_BONUS.includes(b)?`Тип бонуса «${b}»: складывается с другими бонусами`:`Тип бонуса «${b}»: не стакается, берётся лучший`;
for(const a of ABILS)FILTER_DESC[a]='Характеристика: '+a;
for(const s of SKILLS)FILTER_DESC[s]='Проверка навыка: '+s;
const HEALTH_DESC={healthy:'Без ран (0% ран)',bloodied:'Ранено наполовину или больше (≥50%)',wounded:'Есть раны (>0%)'};
const COND_ARG_DESC={'align(ce)':'Мировоззрение: хаотично-злое','size(large)':'Размер: Большой','type(undead)':'Тип существа: Нежить'};
const VALUE_DESC={
  '[STR]':'Модификатор Силы','[DEX]':'Модификатор Ловкости','[CON]':'Модификатор Телосложения',
  '[INT]':'Модификатор Интеллекта','[WIS]':'Модификатор Мудрости','[CHA]':'Модификатор Харизмы',
  '[HSTR]':'Половина модификатора Силы','[BAB]':'Бонус атаки (BAB)','[LVL]':'Уровень персонажа','[CL]':'Уровень заклинателя',
  '1d4':'Кубик d4','1d6':'Кубик d6','1d8':'Кубик d8','+2':'+2 к значению','-2':'−2 к значению'
};
const BONUS_NOTE='Тип бонуса (DataCommon.bonustypes): бонусы одного типа не стакаются — берётся лучший положительный и/или худший отрицательный; circumstance и dodge складываются. Для AC dodge и size складываются, а armor/shield/natural/deflection добавляют только превышение над уже имеющимся бонусом того же типа.';
const DMG_NOTE='Тип урона (DataCommon.dmgtypes): задаёт тип компонента урона в DMG/DMGS/DMGTYPE и участвует в проверках IMMUNE, RESIST, VULN, DR и REGEN.';
function refTip(def){
  return '<span class="tcat">'+esc(def.cat)+'</span><span class="tcode">'+esc(def.tag)+'</span> — '+esc(def.name)+'. '+esc(def.desc)+'<br><span style="color:#a8bcd6">Синтаксис: '+esc(def.syntax)+'</span>';
}
function chipTip(c,field,word){
  const code='<span class="tcode">'+esc(word)+'</span>';
  if(field==='value'){
    let d=VALUE_DESC[word]||'';
    if(word.startsWith('['))d+=' Подстановка вычисляется при наложении эффекта по характеристикам источника: знак [−STR], дробь H (половина), T (треть), Q (четверть) или множитель [2STR]. При отрицательном значении дробь округляется к нулю.';
    else if(word.includes('d'))d+=' Кубик добавляется к броску/урону; модификатор пишется после знака, например '+word+'+2.';
    return '<span class="tcat">Быстрый ввод значения</span>'+code+' — '+esc(d);
  }
  if(field==='condVal'){
    const w=word.toLowerCase();
    const t=TAGMAP[word]||TAGMAP[word[0].toUpperCase()+word.slice(1)];
    if(t)return refTip(t);
    if(HEALTH_DESC[w])return '<span class="tcat">Здоровье</span>'+code+' — '+esc(HEALTH_DESC[w]+'. Проверяется по проценту ран в панели характеристик.');
    if(COND_ARG_DESC[w])return '<span class="tcat">Проверка свойства</span>'+code+' — '+esc(COND_ARG_DESC[w]+'. Сравнивается с полем «Тип / Размер / Мировоззрение» соответствующей панели.');
    const cm=w.match(/^custom\((.+)\)$/);
    if(cm)return '<span class="tcat">Своё условие (custom)</span>'+code+' — ищет среди активных эффектов актора компонент с точным текстом «'+esc(cm[1])+'» (без учёта регистра). Задаётся полем «Свои условия» в панели персонажа или цели.';
    return '<span class="tcat">Условие</span>'+code;
  }
  const w=word.toLowerCase();
  let d=FILTER_DESC[w]||'';
  if(BONUS.includes(w))d+=' '+BONUS_NOTE;
  else if(DMG.includes(w))d+=' '+DMG_NOTE;
  const cat=BONUS.includes(w)?'Тип бонуса':DMG.includes(w)?'Тип урона':RANGE.includes(w)?'Дистанция':SAVES.includes(w)?'Спасбросок':ABILS.includes(w)?'Характеристика':SKILLS.includes(w)?'Навык':'Ключевое слово';
  return '<span class="tcat">'+cat+'</span>'+code+' — '+esc(d);
}
function renderChips(uid){
  uid=+uid;
  const el=document.querySelector(`[data-chips="${uid}"]`);
  const c=comps.find(x=>x.uid===uid);
  if(!el||!c)return;
  const field=activeFieldByUid[uid]||'filter';
  const label=field==='condVal'?'Условие':field==='filter'?'Фильтры':'Значение';
  el.innerHTML='<span class="hint">Подсказки ('+label+'):</span>'+suggestionsFor(c,field).map(w=>{
    const on=chipActive(c,field,w);
    return `<button type="button" class="chip${on?' active':''}" data-toggle-uid="${uid}" data-toggle-field="${field}" data-word="${esc(w)}" data-tip="${esc(chipTip(c,field,w))}">${esc(w)}</button>`;
  }).join('');
}
function refreshChips(){for(const c of comps)renderChips(c.uid);}
function toggleChipWord(c,field,word){
  const cur=String(c[field]||'');
  if(field==='value'){
    const i=cur.toLowerCase().indexOf(word.toLowerCase());
    if(i>=0){
      let next=(cur.slice(0,i)+cur.slice(i+word.length)).replace(/\+{2,}/g,'+').replace(/^[+-]+/,'').replace(/[+-]+$/,'').trim();
      c.value=next||'0';
    } else if(!cur)c.value=word;
    else c.value=/^[\[+-]/.test(word)?cur+word:cur+'+'+word;
  } else {
    const parts=splitTokens(cur);
    const idx=parts.findIndex(t=>t.toLowerCase()===word.toLowerCase());
    if(idx>=0)parts.splice(idx,1);else parts.push(word);
    c[field]=parts.join(field==='condVal'?', ':' ');
  }
}

function renderComps(){
  const box=$('components');
  $('compCount').textContent=comps.length+' компон.';
  if(!comps.length){box.innerHTML='<div class="empty">Компонентов пока нет — добавьте эффект выше или из справочника справа.</div>';renderOutput();return;}
  box.innerHTML=comps.map(c=>{
    const def=TAGMAP[c.tag];
    const allow=def.allow||[];
    const needsVal = def.value==='num'||def.value==='optNum';
    const needsFilter = def.value==='typeOnly' || allow.length>0;
    const condOpts=`<option value="">Без условия</option><option value="IF" ${c.condType==='IF'?'selected':''}>IF (на носителе)</option><option value="IFT" ${c.condType==='IFT'?'selected':''}>IFT (на цели)</option>`;
    return `<div class="component" data-uid="${c.uid}">
      <div class="head">
        <b data-tip="${esc(refTip(def))}">${esc(c.tag)}</b> <span class="hint">${esc(def.name)}</span>
        <span class="cond-badge" data-cond-badge="${c.uid}"></span>
        <button class="sm danger" data-del="${c.uid}" style="margin-left:auto">Удалить</button>
      </div>
      <div class="fields">
        <div><label>Условие (IF / IFT)</label><select data-field="condType" data-uid="${c.uid}">${condOpts}</select></div>
        <div><label>Условие</label><input type="text" data-field="condVal" data-uid="${c.uid}" value="${esc(c.condVal)}" placeholder="bloodied, type(undead)…" ${c.condType?'':'disabled'} style="width:100%"></div>
        <div><label title="Фильтры / тип бонуса / тип урона">Фильтры / тип</label><input type="text" data-field="filter" data-uid="${c.uid}" value="${esc(c.filter)}" placeholder="${esc(allow.slice(0,4).join(', ')||'—')}" ${needsFilter?'':'disabled'} style="width:100%"></div>
        <div><label>Значение</label>${needsVal?`<div class="stepper"><button data-step="-1" data-uid="${c.uid}">−</button><input type="text" data-field="value" data-uid="${c.uid}" value="${esc(c.value)}"><button data-step="1" data-uid="${c.uid}">＋</button></div>`:`<input type="text" value="${def.value==='flag'?'без значения':def.value==='typeOnly'?'тип урона':'условие'}" disabled style="width:100%">`}</div>
        <div class="cell-notes" style="grid-column:1;grid-row:2"></div>
        <div class="cell-notes" style="grid-column:2;grid-row:2"><div class="condres" data-condres="${c.uid}"></div><div class="field-msg" data-err="${c.uid}:condVal"></div></div>
        <div class="cell-notes" style="grid-column:3;grid-row:2"><div class="field-msg" data-err="${c.uid}:filter"></div></div>
        <div class="cell-notes" style="grid-column:4;grid-row:2"><div class="field-msg" data-err="${c.uid}:value"></div></div>
      </div>
      <div class="chips" data-chips="${c.uid}"></div>
      <div class="msg" data-msg="${c.uid}"></div>
    </div>`;
  }).join('');

  initDropdowns(box);

  box.querySelectorAll('[data-del]').forEach(b=>b.onclick=()=>{comps=comps.filter(x=>x.uid!==+b.dataset.del);renderComps();});
  box.querySelectorAll('[data-step]').forEach(b=>b.onclick=()=>{
    const c=comps.find(x=>x.uid===+b.dataset.uid);c.value=stepValue(c.value,+b.dataset.step);renderComps();
  });
  box.querySelectorAll('[data-field]').forEach(inp=>inp.addEventListener('input',()=>{
    const c=comps.find(x=>x.uid===+inp.dataset.uid);
    c[inp.dataset.field]=inp.value;
    if(inp.dataset.field==='condType'){
      if(!inp.value)c.condVal='';
      renderComps(); // смена типа условия меняет доступность поля
    } else {
      updateLive(); // не перерисовываем DOM, чтобы курсор не прыгал в начало
    }
  }));
  updateLive();
}

function condDetail(cond,who){
  return splitCommaClauses(cond).map(p=>condOneDetail(p,who)).join('; ');
}
function condOneDetail(cond,who){
  const a=actors[who], s=String(cond||'').trim().toLowerCase();
  const side=who==='target'?'цель':'носитель';
  if(HEALTH.includes(s))return `${side}: раны ${a.wounds}%`;
  const m=s.match(/^(align|size|type|custom)\s*\(([^)]+)\)$/);
  if(m){
    if(m[1]==='custom')return `${side}: свои условия [${a.custom.join(', ')||'нет'}]`;
    const f=m[1];
    return `${side}: ${f} = ${a[f]||'—'}`;
  }
  return `${side}: состояния [${a.conditions.join(', ')||'нет'}]`;
}

function buildString(){
  const parts=[];let errors=0,skipped=0,warns=0,evalParts=[],checks=[];
  for(const c of comps){
    const v=validateComp(c);
    checks.push({uid:c.uid,v});
    if(v.errs.length)errors++;
    if(v.warns.length)warns++;
    if(v.skipped)skipped++;
    const prefix=c.condType?`${c.condType}: ${c.condVal}; `:'';
    parts.push(prefix+v.text);
    evalParts.push(prefix+v.evalText);
  }
  const dur=+$('duration').value||0;
  const units=$('units').value;
  const apply=$('applyMode').value;
  if(units!=='RND')parts.push(`[UNITS ${units}]`);
  if(apply)parts.push(`[${apply}]`);
  if($('selfTag').checked)parts.push('[SELF]');
  const meta=parts.slice(evalParts.length);
  const durText=dur===0?'длительность = 0 (не тикает)':`длительность = ${dur} ${units==='RND'?'раунд(ов)':units==='MIN'?'мин. (→ '+(dur*10)+' раундов)':'('+units+', не тикает)'}`;
  const extra=[apply?'['+apply+']':'',$('selfTag').checked?'[SELF]':''].filter(Boolean);
  const metaText='Поля эффекта в CT: '+durText+(units==='RND'?' (не входит в подпись, уменьшается в начале хода)':'')+(extra.length?'; '+extra.join(' '):'');
  return {raw:parts.join('; '),evaluated:[...evalParts,...meta].join('; '),metaText,errors,skipped,warns,checks};
}
function renderOutput(b){
  b=b||buildString();
  $('output').innerHTML=b.raw?esc(b.raw).replace(/\[([A-Z]+(?:\s+[^\]]*)?)\]/g,'<span class="tok">[$1]</span>'):'—';
  $('statusLine').textContent = b.errors ? `Ошибок: ${b.errors}` : (b.skipped?`Неактивных компонентов: ${b.skipped}`:(b.warns?`Предупреждений: ${b.warns}`:'Все компоненты допустимы'));
  $('evalLine').textContent = b.evaluated && b.evaluated!==b.raw ? 'С подстановками характеристик: '+b.evaluated : '';
  $('metaLine').textContent = b.metaText;
}
function updateLive(){
  const b=buildString();
  for(const c of comps){
    const v=b.checks.find(x=>x.uid===c.uid).v;
    const row=document.querySelector(`.component[data-uid="${c.uid}"]`);
    if(row){
      row.classList.remove('state-error','state-warn','state-ok');
      row.classList.add(v.errs.length?'state-error':((v.skipped||v.warns.length)?'state-warn':'state-ok'));
    }
    for(const f of ['condVal','filter','value']){
      const e=document.querySelector(`[data-err="${c.uid}:${f}"]`);
      if(e){
        const msg=v.byField[f].length?'⚠ '+v.byField[f].join('; '):(f==='condVal'&&v.warns.length?'⚠ '+v.warns.join('; '):'');
        e.textContent=msg;
        e.className='field-msg'+(v.byField[f].length?'':' warn');
      }
    }
    const el=document.querySelector(`[data-msg="${c.uid}"]`);
    if(el){
      if(v.errs.length){el.className='msg err';el.textContent='';}
      else {el.className=v.skipped?'msg warn':'msg ok';el.textContent=v.skipped?'Условие не выполняется — компонент не сработает':(v.hasToken?'Подстановка: '+v.evalText:'✓ Допустимо');}
    }
    const badge=document.querySelector(`[data-cond-badge="${c.uid}"]`);
    const res=document.querySelector(`[data-condres="${c.uid}"]`);
    if(!c.condType){if(badge)badge.className='cond-badge';if(res){res.className='condres';res.textContent='';}continue;}
    const who=c.condType==='IFT'?'target':'actor';
    const r=checkCondition(c.condVal,who);
    const detail=condDetail(c.condVal,who);
    const state=!r?'no':(v.warns.length?'warn':'ok');
    if(badge){badge.className='cond-badge '+state;badge.textContent=(c.condType==='IFT'?'IFT':'IF')+': '+(!r?'✗ не выполняется':(v.warns.length?'⚠ проигнорировано':'✓ выполняется'));}
    if(res){res.className='condres '+state;res.textContent=(!r?'✗ ':(v.warns.length?'⚠ ':'✓ '))+detail;}
  }
  refreshChips();
  renderOutput(b);
}
function loadSample(){
  comps=[];
  addComp('ATK');comps.at(-1).value='1';comps.at(-1).filter='morale';
  addComp('SAVE');comps.at(-1).value='1';comps.at(-1).filter='will morale';
  addComp('DMG');comps.at(-1).value='1d6';comps.at(-1).filter='good';comps.at(-1).condType='IFT';comps.at(-1).condVal='type(undead)';
  $('duration').value='1';$('units').value='MIN';$('applyMode').value='';$('selfTag').checked=false;
  renderComps();
}
init();
</script>
</body>
</html>
