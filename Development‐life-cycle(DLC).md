Welcome to the Todo-challenge wiki!

# Analyseren
> 09-02-2024

## De opdracht
Ik heb de opdracht gekregen om een applicatie te bouwen waar de gebruiker taken kan toevoegen, bewerken, voltooien en verwijderen. Het moet ook de taken weergeven die de gebruiker heeft toegevoegd. De taken moeten uit een API komen en zo moet de data ook weer uit de API verwijderd en bewerkt kunnen worden. Verder moet de opdracht volledig gemaakt worden in nextjs en wordt er een neppe API voor me aangemaakt waar ik dingen dus mee kan doen. 

Hierbij de opdracht: https://docs.google.com/document/d/1hoY4uB8FhehC4Cy4CbclFpVICtt0DpmOIKyDDtHQeWA/edit?pli=1

Ik heb hiervoor een nieuwe nextjs project aangemaakt. Ik heb daarvoor deze website gebruikt: https://nextjs.org/learn-pages-router/basics/create-nextjs-app/setup

Je krijgt een voorbeeld command om in je terminal te stoppen:
```
npx create-next-app@latest nextjs-blog --use-npm --example "https://github.com/vercel/next-learn/tree/main/basics/learn-starter"
```
Ik heb echter alleen deze command gebruikt: 
```
npx create-next-app@latest
```
Daarna krijg je een reeks aan vragen waar je kiest wat je nodig hebt: 

<img width="775" alt="image" src="https://github.com/modous/Todo-challenge/assets/34092733/cdfe213e-5b71-4885-9166-a99f0ce39553">

Als dit gebeurd is typ je dit om de website lokaal te laten draaien op je device:

```
npm run dev
```
Ook heb ik nodeJS moeten downloaden, ik heb deze link gebruikt: https://nodejs.org/en/download

Verder heb ik in de terminal deze code uitgevoerd om de npm packages te downloaden:

```
npm run dev
```

## Deadline

Ik heb voor deze opdracht geen deadline gekregen. Wel moet ik ervoor zorgen dat de applicatie naar een productieomgeving kan worden gebracht. Dus het moet er goed uitzien met code van kwaliteit. Ook moet er veel aandacht worden besteed aan detail.

<img width="656" alt="image" src="https://github.com/modous/Todo-challenge/assets/34092733/439d7a88-7730-4c10-89c2-ffdae91b0d4f">


## Projectboard

Verder is er een projectboard aangemaakt met issues er in:

<img width="1425" alt="image" src="https://github.com/modous/Todo-challenge/assets/34092733/3296b079-aadb-4463-866c-ec9aa20c385c">

Ik heb deze projectboard over gekopieerd naar mijn repository en hem verder uitgewerkt. Ik heb hiervoor de Moscow en de DLC aan de tickets toegevoegd maar heb ook planning poker toegepast op elke ticket. Verder heb ik ook zelf een paar tickets toegevoegd zoals het maken van schetsen voor alle componenten en het onderzoek doen naar de App router. Zo ziet mijn projectboard er nu uit:

<img width="1429" alt="image" src="https://github.com/modous/Todo-challenge/assets/34092733/e2a35aef-26be-4352-8f9c-33b1ed65770a">

Hierbij nog de link naar mijn projectboard: https://github.com/users/modous/projects/6/views/1?visibleFields=%5B%22Title%22%2C%22Assignees%22%2C%22Status%22%2C76985701%2C76985703%2C76985702%2C76985704%2C%22Labels%22%5D


# Ontwerpen
>12-02-2024

Ik heb voor de opdracht alle onderdelen van de applicatie geschetst:

## Application

Dit is de applicatie die ik moet gaan maken:

<img width="251" alt="image" src="https://github.com/modous/Todo-challenge/assets/34092733/c0a42b95-39ae-4815-8dd2-fd5321aa19e3">

## Breakdown schets

Hierbij een breakdown schets van de applicatie die ik moet gaan maken:

<img width="387" alt="image" src="https://github.com/modous/Todo-challenge/assets/34092733/8a50fc71-e029-4b26-a93e-7d8a7c88fbd3">

Ik heb ook even een breakdown schets gemaakt in Figma voor wat meer overzicht:

<img width="945" alt="image" src="https://github.com/modous/Todo-challenge/assets/34092733/a979a804-7ae0-4b93-9b69-6b9098c104db">


## List component

Ik heb voor de lijst component schetsen gemaakt voor de Loading, Empty en Filled state.

Hierbij de Loading state waarbij je een draaiende icoontje ziet:

<img width="228" alt="image" src="https://github.com/modous/Todo-challenge/assets/34092733/207aec51-9e7c-41a4-b20e-9bb78daf65d2">

De Empty state laat een lichtgrijze text zien met: "Create your first todo"

<img width="330" alt="image" src="https://github.com/modous/Todo-challenge/assets/34092733/320143e9-d433-4ff8-92c7-c21e4fa20cab">

En de Filled state laat een lijstje zien met al je todo's die je hebt aangemaakt:

<img width="288" alt="image" src="https://github.com/modous/Todo-challenge/assets/34092733/07837df1-ac8b-4e6d-a938-2a0f26c5070c">


## Input component

De input component was vrij klein. Hiervoor heb ik alleen 3 states waarbij de input field elke keer veranderd. Het gaat om de Default state, Hover state en de Focus state:

<img width="283" alt="image" src="https://github.com/modous/Todo-challenge/assets/34092733/a5fb76e4-fa88-429e-8377-321e4046b266">

Default state: input veld met de text:"Add a new skill" omringd door een grijze dunne border.

Hover state: De grijze border is nu iets dikker geworden.

Focus state: Wanneer het input veld gefocust is door een tab actie of muisklik dan krijgt deze input veld een blauwe dikke border.

## Button component

Voor de Button component heb ik weer een Default, Hover en Focus state waarbij ik ook nog verschillende grootes van het component heb geschetst waarvan ik zelf mag bepalen welke ik ga gebruiken. Dit geld ook voor de icoontjes:

<img width="321" alt="image" src="https://github.com/modous/Todo-challenge/assets/34092733/131d8385-b081-4206-b8f9-bde26607878e">

<img width="217" alt="image" src="https://github.com/modous/Todo-challenge/assets/34092733/4135bd94-6c0f-4701-87ff-18c06e20af7b">

## ToDoItem component

Voor dit component zijn er weer verschillende states die ik geschetst heb. De Default, Checked, Hover, Hover checkbox en Long text:

<img width="326" alt="image" src="https://github.com/modous/Todo-challenge/assets/34092733/b5568005-2ea1-4991-8ebd-e99b8ff631a7">

<img width="296" alt="image" src="https://github.com/modous/Todo-challenge/assets/34092733/26ec78a5-00d5-4a94-8387-2ba0acef1ac8">

Voor het aanpassen van het input veld zijn er ook een paar states. De Default, Hover en Active state:

<img width="340" alt="image" src="https://github.com/modous/Todo-challenge/assets/34092733/54c7de01-3302-4f7b-b934-19970776bdd3">

Bij de active state heb ik een lijstje met de requirements waaraan de state moet doen:

<img width="328" alt="image" src="https://github.com/modous/Todo-challenge/assets/34092733/e8cd4b56-8c84-4e18-868f-a75ef8cb846e">

- Als je aan het bewerken bent en je drukt op enter, moet hij opslaan
- Als je op escape drukt tijdens het bewerken moet hij je aanpassingen niet doorbrengen
- Als je tab klikt terwijl je aan het aanpassen bent moet hij de aanpassingen opslaan
- Als opslaan niet lukt dan moet hij de waarde resetten naar voorheen

## Icon component

Ik heb 2 icons die ik hoef te gebruiken voor dit project:

<img width="314" alt="image" src="https://github.com/modous/Todo-challenge/assets/34092733/49844c1a-7501-4a93-9108-c9273168255f">

## Drag and drop

Ook heb ik een extra opdracht gekregen waarbij ik de de items in de to do list kan verplaatsten naar wens. Hij moet gedragged en gedropped kunnen worden op de juiste plek met een indicator die aangeeft waar je hem dropt:

<img width="321" alt="image" src="https://github.com/modous/Todo-challenge/assets/34092733/51c7e3bf-7864-418e-bf33-0a23891d77aa">

## Figma ontwerpen

De link naar het Figma ontwerp: https://www.figma.com/file/RSkpovJvxbFqX2DNoqDiwA/Code-challenge?type=design&node-id=0-1&mode=design&t=SKXB1Xgjwm44I0Mb-0
Dit zijn de ontwerpen die ik in Figma heb gekregen:

De applicatie:

<img width="549" alt="image" src="https://github.com/modous/Todo-challenge/assets/34092733/45a035e0-d64b-4c2f-abf8-5d05160b8f9f">


De componenten:

<img width="808" alt="image" src="https://github.com/modous/Todo-challenge/assets/34092733/0dc55363-1f47-4dcc-9a7b-2b3ac69f2f1d">

<img width="931" alt="image" src="https://github.com/modous/Todo-challenge/assets/34092733/53038596-246b-436d-a4ae-67aad576fe66">

In de Icon component heb ik ook een link gekregen waarmee ik straks de icons kan ophalen.

# Bouwen

## Project klaarzetten
>09-02-2024

Ik heb voor het opzetten van het project gebruik gemaakt van : 

```
npm install
```

```
npx create-next-app@latest
```


 Hierna heb ik alle boilerplate code weggehaald om te kunnen beginnen aan mijn project:

https://github.com/modous/Todo-challenge/pull/16



## Feature/18 Create the folder layout for the components
>12-02-2024

Daarna ben ik begonnen aan het structureren van mijn folders en het klaarzetten van mijn layout page. Dit is hoe ik mijn folders heb gestructureerd:

<img width="259" alt="image" src="https://github.com/modous/Todo-challenge/assets/34092733/2e599d88-43e0-4d6a-96e8-ade6909ae78f">

Ik gebruik de App router en geen pages. Het is op deze manier iets ingewikkelder maar dit is ook hoe ze te werk gaan binnen het bedrijf. Als er meerdere pagina's aangemaakt zouden moeten worden zouden er folders in de App map komen die functioneren als de nieuwe pagina.

Ook heb ik op de page zelf alvast een H1 gemaakt met daaromheen een section en een main element:

```typescript
main className={styles.main}>
        <section className={styles.todoSection}>
          <h1 className={styles.h1}>Todo list</h1>
        </section>
      </main>
```

Hiernaast heb ik ook alvast wat globale custom property's klaargezet die ik straks kan gebruiken:

```css
:root{
  --font-family: 'Inter', sans-serif;
  --primary-color: #000000; 
  --secondary-color: #6c757d; 
  --background-color: #EBEBEB; 
  --text-color: #343a40; 
  --border-radius: 0.25rem; 
  --box-shadow: 0 2px 4px rgba(0, 0, 0, 0.1);
  --border-color: rgba(128, 128, 128, 0.1);
  --transition-duration: 0.3s;
  --font-weight: 700;
  --font-size: 40px;
  --line-height: 48px; 
}
```







Mijn Layout page ziet er als volgt uit:

```typescript
import type { Metadata } from "next";
import { Inter } from "next/font/google";
import "../styles/globals.css";


export const metadata: Metadata = {
  title: "Todo App",
  description: "Make a Todo application in nextjs",
};

const inter = Inter({ subsets: ["latin"] });

export default function RootLayout({
  children,
}: Readonly<{
  children: React.ReactNode;
}>) {
  return (
    <html lang="en">
      <body className={inter.className} >{children}</body>
    </html>
  );
}
```

Ik importeer Metadata voor de titel en de descriptie van de applicatie, Inter voor de font die gevraagd werd in de opdracht maar ook importeer ik een global.css file waarin ik alle globale custom property's heb vastgesteld.

Ik maak een variabele die ik de naam Inter geef en de font mee importeer uit google:

```typescript
const inter = Inter({ subsets: ["latin"] });
```
En ik geef de body een classname waar ik de Inter constant instop:

```typescript
return (
    <html lang="en">
      <body className={inter.className} >{children}</body>
    </html>
  );
```

in de body heb ik {children} staan daar komt alle content van alle pagina's

Omdat ik de global.css file aanroep in het layout document kan ik alle custom property's gebruiken die op elke pagina staan.



## feature/7 fetch todos from api endpoint
>13-02-2024

Voor deze ticket heb ik eerst de API geconnect op deze manier:

```typescript
async function getData() {
  const result = await fetch(
    "https://65c53ee5dae2304e92e41ae7.mockapi.io/api/todos/"
  );
  // The return value is *not* serialized
  // You can return Date, Map, Set, etc.

  if (!result.ok) {
    // This will activate the closest `error.js` Error Boundary
    throw new Error("Failed to fetch data");
  }

  return result.json();
}
```
Ik fetch data van de API link die ik heb toegevoegd waarna ik een kleine if statement heb geschreven wat ervoor zorgt dat als het resultaat van de fetch "false" is hij een error message teruggeeft met: "Failed to fetch data".

Als dit niet zo is krijg je de data terug in Json. 

In mijn Home functie maak ik een variabele aan die data heet. Deze wacht op de data die hij ophaalt voordat hij verder gaat met de functie:

```typescript
export default async function Home() {
  const data = await getData();
 console.log(data)
```

Door een console.log(data) te doen nadat hij de data heeft opgehaald krijg je data terug in je terminal. Nu alleen nog tonen van de data.

Ik heb een list component aangemaakt waar ik de lijst uit de api ga laten zien.

Ik heb in mijn src folder een folder aangemaakt met de naam types. Hierin zit een type bestand waar ik al mijn type's ga definiëren:

```typescript
export type TodoItem = {
    id: string;
    title: string;
  };
  
```

Voor nu zit er alleen een TodoItem type in met een id die een string terug geeft en een titel die een string terug geeft. Deze exporteer ik en importeer ik in mijn list component.

```typescript
import { TodoItem } from "../../types/type";
```

Door middel van de code die ik hier gebruik maak ik een soort definitieve structuur van de props die ik meegeef(in dit geval: id:string en title:string):

```typescript
interface ListProps {
  data: TodoItem[];
};
```

Ik stop hier een array van alle TodoItems in data. Ik heb een functie gemaakt die checkt of data gelijk is aan 0. Als dit zo is dan geeft hij een paragraaf terug met text die zegt: "Create your first todo":

```typescript
function List({data}: ListProps){
  //This is the Empty state. If the array that i get from the Api is empty i return a paragraph
  if (data.length === 0) {
    return (
      <div className={Styles.emptyState}>
        <p>Create your first todo</p>
      </div>
    );
  }
```

Now all I have to do is return the data in a ul li giving every li a separate key:id and showing the title.

```typescript
return (
    <ul className={Styles.ul}>
      {data.map((item) => (
        <li className={Styles.border} key={item.id}>
          {item.title}
          
        </li> 
      ))}
    </ul>
  );
```

## Feature/8 Create TodoListItem component
>14-02-2024

vandaag heb ik gewerkte aan de TodoListitem component. Ik heb weer een interface gemaakt waar id en title in zitten. Ik roep deze interface aan: 

```typescript
 interface ITodoItem {
   id: string;
  title: string;
}
```

die stop ik in Item:

```typescript
interface TodoItemProps {
  item: ITodoItem;
  children: React.ReactNode;
}
```

ook heb ik children in de interface. Hierdoor maak ik de component straks herbruikbaar. Ik maak weer een nieuwe functie die TodoItem heet. waar ik children meegeef als prop:

```typescript
export default function TodoItem({ children }: TodoItemProps) {
  return (
    <li className={Styles.border}>
      <Checkbox />
      {children}
    </li>
  );
}
```

Children is nu wat jij bepaald dat het is op de pagina waar je het gebruikt. Als voorbeeld gebruik ik hem in de list component: 

```typescript
return (
    <ul className={Styles.ul}>
      {data.map((item) => (      
        <TodoItem item={item} key={item.id} >
         {item.title}
        </TodoItem>
      ))}
    </ul>
  );
```

Zoals je ziet importeer ik de TodoItem component en zet ik de item er in en een key zodat elke list item uniek blijft. de {item.title} is de child en ik kan dit veranderen naar alle data die ik opgehaald wil zien worden. bijvoorbeeld als ik item.id doe krijg ik alle id's terug in een array. De data.map zorgt ervoor dat de item in de array elke keer weer door de functie gaat.


Ook heb ik de checkbox component gemaakt. Die ziet er zo uit:

```typescript
"use client";

import React, { useState } from "react";
import Style from "./checkbox.module.css";


export default function Checkbox() {
  const [isChecked, setIsChecked] = useState(false);

  const handleChange = () => {
    setIsChecked((prev) => !prev);
  };
  const checkboxClass = isChecked ? Style.checked : Style.checkbox;

  return (
    <div>
      <input
        className={checkboxClass}
        type="checkbox"
        onChange={handleChange}
      />
    </div>
  );
};
```

Ik moet omdat ik een interactieve element maak in nextjs UseState gebruiken. Om UseState te gebruiken moet ik client side rendering gebruiken. In nextjs wordt automatisch server side rendering gebruikt. Om mijn component client side te runnen moet ik dit bovenin mijn component pagina zetten:

```typescript
"use client";
```

hier definieer ik of de checkbox gecheckt is of niet. Hij is eerst false, dus de box is niet gecheckt:

```typescript
 const [isChecked, setIsChecked] = useState(false);
```

Hiermee check ik of isChecked true is. Als hij true is dan krijgt hij andere styling. 

```typescript
const handleChange = () => {
    setIsChecked((prev) => !prev);
  };
  const checkboxClass = isChecked ? Style.checked : Style.checkbox;

```

de checkboxClass is een one line if statement waarbij hij checkt of isChecked true is. Als dit zo is krijgt hij Style.checked als styling en anders Style.checkbox.


daarna return ik een div met daarin een input element als type checkbox:

```typescript
return (
    <div>
      <input
        className={checkboxClass}
        type="checkbox"
        onChange={handleChange}
      />
    </div>
  );
```

de className geef ik als styling de variabele checkboxClass en heb ik een onChange die checkt of hij wel of niet gecheckt is.



## Feature/8 Create TodoListItem component
>19-02-2024

Ik heb onderzocht wat de manieren zijn van het stylen van en weergeven van data, ik heb hier een voorbeeld van hoe je de styling van een prullenbak icoontje kan laten zien wanneer deze gehovered wordt of niet:

1. De JS methode: 

```typescript
 {isHovering ? <i>🗑️</i> : null}
```
2. CSS methode inline styling:

```typescript
<i style={{ visibility: isHovering ? "visible" : "hidden" }}>🗑️</i>
```

3. CSS methode CSS modules:

```typescript
<i className={isHovering ? Styles.visible : Styles.hidden}>🗑️</i>
```

Ik ga gebruik maken van nummer 3. CSS methode CSS modules omdat dat de meest nette mannier is wat ook in de praktijk vaak wordt gebruikt.


Ik heb ook gebruik gemaakt van React classnames. Dit is een manier om meerdere classes mee te geven aan bijvoorbeeld een div of span in nextjs. Ik heb hiervoor deze blog gelezen: https://medium.com/2359media/why-react-classnames-is-a-lifesaver-and-how-you-should-use-it-if-you-arent-already-b25a44ed5603

In dit artikel vind je ook een sandbox waarbij er een voorbeeld code wordt getoond: https://codesandbox.io/p/sandbox/example-using-classnames-utility-hyuzb?file=%2Fsrc%2FApp.js%3A18%2C28-18%2C35&from-embed=

Deze link heb ik gebruikt om de packages te installeren: https://www.npmjs.com/package/classnames

Zo ziet het er uit:

```typescript
//import van packages
import classnames from "classnames";

 <span
        className={classnames("title", {
          [styles.completed]: isChecked,
        })}
      >
        {children}
      </span>
```

Zo zie je dat "title" een naam van mijn class is en mijn completed class wordt toegepast wanneer isChecked true is.


## Feature/8 Create TodoListItem component
>20-02-2024

Ik heb vandaag in plaats van de svg hardcoded in mijn styles te zetten gebruik gemaakt van een library die hem nu importeert.

Dit heb ik op de volgende manier aangepakt:

```typescript
import { HiMiniTrash } from "react-icons/hi2";

export function TrashIcon() {
  return (
    <button className={styles.button} type="button">
      <HiMiniTrash className={styles.icon}/>
    </button>
  );
}
```
Ik heb react-icons als package eerst geïnstalleerd en daarna geïmporteerd door middel van de code overnemen van deze website. Je klikt hier een icon aan waarna je de juiste import syntax krijgt: https://react-icons.github.io/react-icons/search/#q=hitrash

<img width="582" alt="image" src="https://github.com/modous/Todo-challenge/assets/34092733/98db0900-9a3d-468f-8618-1d82d6fae6f8">

Ook heb ik alle export defaults weggehaald omdat het dan meer overzichtelijker en duidelijker is waar welke component vandaan komt.

Als voorbeeld heb ik hier de checkbox component: 

```typescript
export function Checkbox({ checked, onChange }: CheckboxProps) {
  const checkboxClass = checked ? styles.checked : styles.checkbox;

  return (
    <div>
      <input
        className={checkboxClass}
        type="checkbox"
        checked={checked}
        onChange={() => onChange(!checked)}
      />
    </div>
  );
}
```

Zoals je ziet doe ik alleen export function. Om deze functie te gebruiken als component in een andere file importeer ik hem nu zo:

```typescript
import { Checkbox } from "../checkbox/Checkbox";
```

Ik ben nu geforceerd om de zelfde functie naam te gebruiken als die in checkbox zit: Checkbox. Als je wel gebruik maakt van export default dan mag je als import zelf een naam verzinnen en dan werkt het ook. Alleen krijg je dan het probleem dat je wellicht je component naam niet duidelijk opschrijft waardoor het soms onduidelijk wordt wat je component precies is of doet.


Ook heb ik gewerkt aan het aanpassen van de titel. Daarvoor heb ik deze regel code gebruikt:

```typescript
interface TodoItemProps {
  item: ITodoItem;
  children: React.ReactNode;
  onTextChange: (text: string) => void;
}

export function TodoItem({ item, onTextChange }: TodoItemProps) {
  const [isChecked, setIsChecked] = useState(item.completed);
  const [editTitle, setEditTitle] = useState(item.title);

```
Ik maak hier een const aan die editTitle heet maar ook een functie die setEditTitle heet. Deze functie past de variabele elke keer aan. In editTitle zit useState die ik import uit react die ik de waarde item.title meegeef. item is de prop die ik meegeef in de TodoItem functie. Maar omdat ik alleen de titel wil laten zien die in item zit doe ik dus item.title . 

Ik heb in mijn interface een functie aangemaakt die onTextChange heet met de parameter text die een string terugverwacht en niks teruggeeft(void):

```typescript
interface TodoItemProps {
  item: ITodoItem;
  children: React.ReactNode;
  onTextChange: (text: string) => void;
}
```

Met de volgende functie zorg ik ervoor dat je dingen kan typen in het veld:

```typescript
const handleTextChange = (e: React.ChangeEvent<HTMLInputElement>) => {
    setEditTitle(e.target.value);
  };
```

In mijn input element doe ik dan onChange={handleTextChange} waardoor hij de functie uitvoert wanneer je iets veranderd in het input element:

```typescript
 <input
          autoFocus
          className={classnames({
            [styles.completed]: isChecked,
            [styles.title]: true,
          })}
          onClick={() => setIsEditing(true)}
          onBlur={handleSave}
          onChange={handleTextChange}
          value={editTitle}
          onKeyDown={handleKeyPress}
        ></input>
```
Ook heb ik een variabele isEditing aangemaakt die checkt of je aan het editen bent ofniet:

```typescript
 const [isEditing, setIsEditing] = useState(false);
```
Als value geef je in de input element editTitle aan die dus door setEditTitle elke keer veranderd wordt:

```typescript
 value={editTitle}
```

Hiermee kunnen we ook gelijk regelen dat wat je intypt in het input element ook daadwerkelijk opslaat wanneer je klaar bent. Ik heb hiervoor weer een aparte variabele aangemaakt die handleSave heet en die ziet er zo uit:

```typescript
const handleSave = () => {
    onTextChange(editTitle);
    setIsEditing(false);
  };
```

De onTextChange waar dus de geüpdate tekst in zit(editTitle) en eindigt met setIsEditing die op 'false' wordt gezet. Hierdoor ga je uit de edit state. Waar ik deze functie aanroep is in de input element waar ik onBlur={handleSave} doe:

```typescript
 <input
          autoFocus
          className={classnames({
            [styles.completed]: isChecked,
            [styles.title]: true,
          })}
          onClick={() => setIsEditing(true)}
          onBlur={handleSave}
          onChange={handleTextChange}
          value={editTitle}
          onKeyDown={handleKeyPress}
        ></input>
```
nu elke keer wanneer er op tab wordt gedrukt of ik ga of buiten het veld klik dan voert hij de functie uit en slaat hij dus op wat ik neergezet had.

Ook heb ik een snelle if statement gedaan waarbij hij checkt of ik in de edit state zit of niet. Zo toont hij de span met daarin de aangepaste  title die ik voor nu nog niet uit de API haal omdat ik daar nog niks update, voor nu lokaal dus. En als de edit state op true is dan wordt de tekst een input element waarbij ik dus de titel in kan gaan aanpassen:

```typescript
 {isEditing ? (
        <input
          autoFocus
          className={classnames({
            [styles.completed]: isChecked,
            [styles.title]: true,
          })}
          onClick={() => setIsEditing(true)}
          onBlur={handleSave}
          onChange={handleTextChange}
          value={editTitle}
          onKeyDown={handleKeyPress}
        ></input>
      ) : (
        <span
          className={classnames({
            [styles.completed]: isChecked,
            [styles.spanTitle]: true,
          })}
          onClick={() => setIsEditing(true)}
        >
          {editTitle}
        </span>
      )}
```

en de handle on pressing enter: 
```typescript
 // Function to handle pressing Enter key
  const handleKeyPress = (e: React.KeyboardEvent<HTMLInputElement>) => {
    if (e.key === "Enter") {
      handleSave();
    }
  };
```

## Feature/8 Create TodoListItem component
>21-02-2024

Als laatst heb ik een functie gemaakt die ervoor zorgt dat wanneer je escape klikt de handleCancel functie wordt uitgevoerd:

```typescript
 // function to cancel when pressing escape
  const handleKeyEscape = (e: React.KeyboardEvent<HTMLInputElement>) => {
    if (e.key === "Escape") {
      handleCancel();
    }
  };
```
 
ik doe precies hetzelfde als bij het klikken van de enter knop. Hierna heb ik de handleCancel functie aangemaakt:

```typescript
const handleCancel = () => {
    setEditTitle(item.title);
    setIsEditing(false);
  };
```
Ik zorg er hier voor dat de setEditTitle(de titel die ik dus zojuist hebt aangepast) de item.title wordt(die in de api staat) Hierdoor wordt voordat je data opslaat in de api de oude api titel gerenderd en wordt de setEditing op false gezet waardoor je uit de edit mode gaat. Dus zie je uiteindelijk weer de oude data die er in stond.


Verder heb ik css reset toegevoegd. Hiermee zorg ik dat alle standaard css van de browser wordt overschreven zodat we geen diversiteit hebben wanneer we de applicatie openen op een andere browser. 

Ik gebruik hierbij deze link: https://meyerweb.com/eric/tools/css/reset/

Ik maak hiervoor een nieuwe css file aan die ik reset.css noem en importeer in mijn global.css:

<img width="175" alt="image" src="https://github.com/modous/Todo-challenge/assets/34092733/15588645-4d1a-4ecf-9cf0-d723e19ba72b">


## Feature/9 Create button component
>21-02-2024

Voor het maken van de button component ben ik eerst begonnen met het definiëren van de types. Dit deed ik in een interface zo zag hij er uit:

```typescript
interface ButtonProps extends ComponentProps<"button"> {
  size?: "sm" | "md" | "lg";
  icon?: React.ReactNode;
}
```
Zoals je ziet zitten er maar 2 types in, size en icon. Beide hebben een vraagteken ervoor, dit betekend dat ze conditional zijn. Met andere woorden je mag er voor kiezen of je ze gebruikt of niet. Door extends ComponentProps<"button"> te doen importeert hij eigenlijk alle props die een normale button element zou kunnen hebben in de ButtonProps interface zo hoef ik niet alle types zelf te definiëren. 

Dit is mijn Button functie die ik exporteer:

export function Button({
  children,
  type = "button" ,
  size = "md",
  icon,
  className,
  ...props
}: ButtonProps) {
  return (
    <button
      className={classnames("button", type, size, className)}
      {...props}
    >
      {icon}
      {children}
    </button>
  );
}

Als je goed naar mijn props kijkt dan zie je op het eind: ...props staan. Dit zorgt ervoor dat alle props die ervoor komen worden opgeslagen in props. Als je dan in mijn return kijkt in button. Dan zie je dat ik classnames gebruik en daarna {...props} dit zorgt ervoor dat alle overige property's die dus nog niet genoemd zijn ook worden meegegeven in button. 

Hier nog een voorbeeld voor hoe je ...props nog meer kan gebruiken: 

```typescript
const test = {
  name: "asd",
  age: 132,
  city: "amsterdam"
}

const {name, ...other} =
```

Zoals je ziet wordt name wel in de const genoemd maar zijn age en city in other. Dit wordt blijkbaar ook veel gebruikt door frontenders.

## Feature/9 Create button component
>22-02-2024

Vandaag heb ik gewerkt aan de classnames en de verschillende styling van de button property's:

```typescript
 <button
      className={classnames(
        styles.button,
        {
          [styles.primary]: variant === "primary",
          [styles.secondary]: variant === "secondary",
          [styles.sm]: size === "sm",
          [styles.md]: size === "md",
          [styles.lg]: size === "lg",
        },
        className
      )}
      type={type}
      {...props}
    >
```

Door elke variant en size een andere styling te geven hoef je alleen nog maar in het ophalen van de component aan te geven welke variant of size je wilt hebben. Hier heb ik dat gebruikt in mijn TodoItem component waar ik de button dus importeer en de juiste waarde geef die ik wil hebben: 

```typescript
 <Button
        className={classnames({
          [styles.deleteButton]: true,
        })}
        type="button"
        variant="secondary"
        size="md"
      >
        <HiMiniTrash className={styles.icon} />
      </Button>
```

Zo kan ik kiezen welke variant of size ik wil. In mijn button css heb ik dit allemaal gedefinieerd.



## Feature/10 Create input component
>22-02-2024

Ook werkte ik vandaag aan mijn input component. Daarvoor heb ik weer eerst een interface gemaakt voor alle default html elementen die een input type bevatten:

```typescript
import { ComponentProps } from "react";
import styles from "./Index.module.css";

interface IInputProps extends ComponentProps<"input"> {
  value?: string;
  type?: "text" | "checkbox";
}

export function Input({ value, onChange, type, ...props }: IInputProps) {
  return <input type={type} {...props}></input>;
}
```

Daarna ben ik de Input functie gaan schrijven waarbij ik alle props die ik nodig heb definieer. En return ik de input met de type en alle waarden die ik nodig zou moeten hebben. Ik heb value en type weer optioneel gemaakt omdat dit niet overal verplicht is.

## Feature/10 Create input component
>26-02-2024

Vandaag heb ik de input component compleet gemaakt door de button en de placeholder toe te voegen. Ik heb de design uit Figma overgenomen en geïmplementeerd in mijn project. En heb daarna een pull request gedaan. Ook heeft Jaer me verteld hoe ik met een handige manier specifieke styling kan geven aan bepaalde elementen. Zo heb ik als voorbeeld iconOnly waarbij alleen het icoontje getoond wordt en niet nog extra text. Dit doe ik zo: 

```typescript
<button
      className={classnames(
        styles.button,
        {
          [styles.primary]: variant === "primary",
          [styles.secondary]: variant === "secondary",
          [styles.sm]: size === "sm",
          [styles.lg]: size === "lg",
          [styles.iconOnly]: icon && !children,
        },
        className
      )}
      type={type}
      {...props}
    >
      {icon}
      {children}
    </button>
```

Zoals je ziet heb ik een style met iconOnly waarbij er staat als icon er is en children er niet zien dan past hij de iconOnly style toe waarbij ik alleen een bepaalde padding meegeef. In de button zijn alle props optioneel en kan daarom kiezen welke props ik wel en niet gebruik als component.

Verder heb ik ook de icon prop gebruikt op deze manier:

```typescript
<Button
        className={classnames({
          [styles.deleteButton]: true,
        })}
        type="button"
        size="sm"
        variant="secondary"
        icon={<HiMiniTrash />}
      />
    </div>
```

Hier stop ik de icon die ik importeer direct in mijn icon prop in plaats van als child in de button. Scheelt code en maakt het overzichtelijker.


## Feature/10 Create input component
>28-02-2024

Ik heb voor mijn checkbox de styling veranderd. Ik ga namelijk nu alleen de styling van de checkbox mee maar zou hem in een andere component niet verder kunnen veranderen. Mijn input ziet er nu zo uit: 

```typescript
 export function Checkbox({
  className,
  onChange,
  onCheckedChange,
  ...props
}: ICheckboxProps) {
  const handleChange = (event: ChangeEvent<HTMLInputElement>) => {
    onChange?.(event);
    onCheckedChange?.(event.target.checked);
  };
  return (
    <input
      {...props}
      className={classnames(styles.checkbox, className)}
      type="checkbox"
      onChange={handleChange}
    />
  );
}
```

Ik heb className als prop meegegeven waardoor hij nu  de checkbox styling pakt maar ook de overige className die je in een component gebruikt om de checkbox te stylen. Hij overwrite zo de standaard checkbox styling die ik meegeef.

Een button krijgt de styling niet automatisch mee die je aangeeft in de layout omdat buttons hun eigen standaardstijling hebben van de browser. Dus moet je specifiek in die button ook aangeven dat je bepaalde styling wilt gebruiken als bijvoorbeeld de font family.

## Feature/4 allow user to complete a todo
>06-03-2024

Om de api up te daten moest ik een nieuwe functie aanmaken die updateData heet. Ook heb ik eerst de API URL in een variabele gestopt zodat ik hem makkelijker kan aanpassen in de toekomst als de url bijvoorbeeld veranderd. Zo ziet de API URL er uit:

```typescript
const API_URL = "https://65c53ee5dae2304e92e41ae7.mockapi.io/api/todos/";
```

Het bedrijf Move heeft als code conventie dat alle constanten die niet veranderen met full caps geschreven worden. 

hierbij de updateData functie: 

```typescript
async function updateData(todoID: number, data: any) {
  try {
    const response = await fetch(API_URL + `${todoID}`, {
      method: "PUT",
      headers: {
        "Content-Type": "application/json",
      },
      body: JSON.stringify(data),
    });

    const result = await response.json();
    return result;
  } catch (error) {
    console.error("Error:", error);
  }
}
```

ik heb 2 argumenten meegegeven in de functie: todoID met type number en data met type any. Ik zorg aan de hand van de todoID ervoor dat elke object in de API een bepaalde id meekrijgt. Hierdoor kunnen we specifieke data veranderen in de API. Met data:any zorgen we ervoor dat alle data in de api wordt opgehaald als json string:

```typescript
body: JSON.stringify(data),
```
waarna we de response afwachten die in json wordt weergeven en hem in de nieuwe variabele 'result' stoppen: 

```typescript
const result = await response.json();
```

en we de result daarna returnen:

```typescript
return result
```

Bij de getData functie hoefden wij geen method: "GET" in de fetch te stoppen omdat hij GET standaard meegeeft. Bij de updateData functie moeten wij niet iets ophalen maar iets invoegen. Daarom gebruiken wij Method: "PUT". 

Als er wat mis gaat bij het fetchen van de API dan is er een Catch die dit opvangt waarbij je de error message terugkrijgt in de console: 

```typescript
catch (error) {
    console.error("Error:", error);
  }
```

Verder heb ik gewerkt met useState. Dit is een React Hook waarbij je de state van functionele component kan aanpassen. Dit is hoe het werkt: 

<img width="732" alt="image" src="https://github.com/modous/Todo-challenge/assets/34092733/849681d7-4a11-47d7-842e-3b5c51d6969b">

Dit is hoe ik het heb aangepakt: 

```typescript
export default function Home() {
  const [todos, setTodos] = useState<ITodoItem[]>([]);
```

zoals je ziet heb ik een useState waarbij ik een const todos heb en een functie setTodos waarmee ik deze const kan aanpassen. Ik gebruik de interface ITodoItem[] waarmee ik alle data uit de API ophaal. Zo ziet de interface er uit: 

```typescript
interface ITodoItem {
  id: number;
  title: string;
  completed: boolean;
  createdAt: string;
}
```
Hierna heb ik in mijn home functie een handleTodoChange functie aangemaakt die ervoor zorgt dat als als er iets veranderd hij dan ook update in de browser(client side). 

```typescript
const handleTodoChange = async (id: number, state: ITodoItem) => {
    const newData = await updateData(id, state);
    setTodos((todos) => todos.map((todo) => (todo.id === id ? newData : todo)));
  };
```

Ik geef 2 argumenten mee in deze functie: id:number en state:ITodoItem. Deze parameters zet ik in de updateData functie.
Deze functie is asynchroon waardoor hij dus op zichzelf werkt en ik de await kan gebruiken om te wachten tot updateData in is geladen, die ik daarna weer in een nieuwe variabele stop die newData heet. 

Hierna gebruik ik weer de setTodos functie die de lijst met todos ophaalt. Hij returned dan weer de todos met .map waarmee hij door elke todo gaat en checkt of de todo.id hetzelfde is als de id en laat dan newData zien en anders de oude todo lijst.

Als laatst geven we de todos van useState mee als data aan de TodoList component en geven we handleTodoChange mee aan de prop onTodoChange:

```typescript
<TodoList data={todos} onTodoChange={handleTodoChange} />
```

om te regelen dat als het input veld leeg is bij het wijzigen van de titel hij niet leeg opslaat heb ik deze regel code in de handleTodoChange functie gestopt:

```typescript
 if (state.title.trim() === "") {
      // If the title is empty, return without updating the todo
      return;
    }
```
hij kijkt of de titel gelijk is aan een lege string door trim zorgt hij er ook voor dat alle spaties ook weg worden gehaald zodat hij niet alleen een spatie teruggeeft.


## Feature/26 implement optimistic ui
>19-03-2024

Vandaag heb ik aan de ticket gewerkt: implement optimistic UI. Ik moest hier ervoor zorgen dat er eigenlijk geen laadtijden zijn voor de gebruiker en je dus eerst ziet wat je hebt gedaan en wanneer je response terug krijgt van de server dan wordt er gecheckt of het goed is gegaan of niet. 

Ik ben begonnen met de delete functie optimistisch maken. Zo ziet mijn code eruit:

```typescript
const handleDeleteTodo = async (todoID: number) => {
    const prevTodos = [...todos];
    const deletedTodo = todos.find((todo) => todo.id === todoID);
    if (!deletedTodo) return;

    setTodos(todos.filter((todo) => todo.id !== todoID));

    try {
      await deleteData(todoID);
    } catch (error) {
      console.error("Failed to delete todo:", error);
      window.alert("Failed to delete todo. Please try again later.");
      setTodos(prevTodos);
    }
  };
```
Ik maak eerst een copy van alle todos en zet die in prevTodos. Daarna maak ik een variabele aan waar ik de gedelete todo in zet. Ik check dit door gebruik te maken van ".find". Hij gaat hier door elk id in de array en checkt of de id overeenkomt met de id van de button die we hebben aangeklikt. Waarna ik nog een if statement heb die je uit de functie returned als de id niet gevonden kan worden. In principe als alles werkt is deze deleteTodo niet nodig.

Nu de belangrijke gedeelte, de setTodos van de useState. Ik update todos in useState met de argumenten die ik in de setTodos stop. Hier maak ik een nieuwe array met de filter functie en ga langs elke todo en check of het id overeenkomt met het id van de deleteknop. Alle todos waarbij de id's niet overeenkomen met het id van de deleteknop worden in de nieuwe array gestopt:

```typescript
setTodos(todos.filter((todo) => todo.id !== todoID));
```

Nadat dit is gebeurd wachten we op de data van de api en checken we of het goed is gegaan of niet:

```typescript
 try {
      await deleteData(todoID);
    } catch (error) {
      console.error("Failed to delete todo:", error);
      window.alert("Failed to delete todo. Please try again later.");
      setTodos(prevTodos);
    }
```
als er iets mis is gegaan kom je bij de catch en stop ik de copy van de oude todos in setTodos en krijg je dus de oude versie te zien van de todos zonder de gedelete todo.


Hierna ben ik gaan werken aan de handleTodoChange:

```typescript
const handleTodoChange = async (id: number, state: ITodoItem) => {
    const prevTodos = [...todos];
    if (state.title.trim() === "") {
      return;
    }

    const updatedTodo = todos.find((todo) => todo.id === id);
    if (!updatedTodo) return;

    setTodos((prevTodos) =>
      prevTodos.map((todo) => (todo.id === id ? { ...todo, ...state } : todo))
    );

    try {
      await updateData(id, state);
    } catch (error) {
      console.error("Failed to update todo:", error);
      setTodos(prevTodos);
    }
  };
```

Hier maak ik weer een oude state van de todos. waarna ik met setTodos weer een argument meegeef dat een array is met alle todos. hij gaat langs elke item in de array met .map en mergt de nieuwe todo met de nieuwe state van de item in de array. Dit wordt gecheckt met het todo.id en het id van het element waar je op zit.

hierna halen we weer data op uit de api en checken we of het goed is gegaan:

```typescript
try {
      await updateData(id, state);
    } catch (error) {
      console.error("Failed to update todo:", error);
      setTodos(prevTodos);
    }
```

als het fout is gegaan zetten we de oude todo state weer in setTodos en krijg je de oude state dus weer te zien.


En als laatst de handleAddTodo functie:

```typescript
const handleAddTodo = async (todo: IAddTodoItemData) => {
    const prevTodos = [...todos];
    const newTodoData: IAddTodoItemData = {
      title: todo.title,
      completed: false,
    };

    setTodos((prevTodos) => [
      ...prevTodos,
      { id: -1, createdAt: "", ...newTodoData },
    ]);

    if (todo.title.trim() === "") {
      return;
    }

    try {
      const addedTodo = await addData(newTodoData);
      setTodos((prevTodos) =>
        prevTodos.map((todo) => (todo.id === -1 ? { ...addedTodo } : todo))
      );
    } catch (error) {
      console.error("Failed to add new todo:", error);
      setTodos(prevTodos);
    }
  };
```


In mijn code voeg ik een nieuw todoitem toe aan mijn state met behulp van de variabele newTodoData. Deze variabele vertegenwoordigt een nieuw todo-item dat aan mijn todo-lijst wordt toegevoegd. Aangezien de API automatisch id en createdAt genereert voor nieuwe items, hoef ik deze niet extra toe te voegen aan het type IAddTodoItemData.

Binnen de setTodos functie voeg ik het nieuwe todoitem toe aan mijn bestaande todolijst. Ik wijs een tijdelijke id van -1 toe aan dit nieuwe item, omdat deze waarde nooit wordt gebruikt door een ander todo-item uit de API. De createdAt moet een string zijn, en de rest van de gegevens van het nieuwe todo-item wordt toegevoegd aan het einde van de objectdefinitie.

Vervolgens roep ik de API aan om de nieuwe todo toe te voegen en wacht ik op een reactie. De gegevens van het toegevoegde todo-item worden vervolgens opgeslagen in de variabele 'addedTodo'. Dit stelt me in staat om eventuele gegevens die door de backend zijn gegenereerd, zoals een definitieve id, op te halen en de state van mijn applicatie bij te werken.

```typescript
 try {
      const addedTodo = await addData(newTodoData);
      setTodos((prevTodos) =>
        prevTodos.map((todo) => (todo.id === -1 ? { ...addedTodo } : todo))
      );
    } catch (error) {
      console.error("Failed to add new todo:", error);
      setTodos(prevTodos);
    }
```

Binnen de setTodos functie gebruik ik opnieuw de map methode om door de oude todo's te itereren en te controleren welke todo overeenkomt met de -1 id die we aan het toegevoegde todoitem hebben toegewezen. Als deze overeenkomst wordt gevonden, wordt het nieuwe todoitem met de bijgewerkte gegevens vanuit de API vervangen. In het tegenovergestelde geval behoudt het todo-item zijn oorspronkelijke gegevens.






# Integreren

## Pull request Feature/11 setup nextjs project
>09-02-2024 

https://github.com/modous/Todo-challenge/pull/16
Ik heb na het klaarzetten van mijn nextjs project een pull request gedaan. Ik heb hiervoor in de titel heel specifiek de ticket naam en nummer in gezet en zit daar ook de link naar mijn ticket in:

<img width="947" alt="image" src="https://github.com/modous/Todo-challenge/assets/34092733/a47933c6-d56b-4b6a-8fbe-f85cc62486ed">

Ik heb hierna een bericht gestuurd naar mijn buddy Jaer, die mij nog feedback heeft gegeven. Ik moest namelijk de template code nog weghalen. Nadat ik de comments geresolved had heb ik weer een bericht via Slack naar Jaer gestuurd die hem toen heeft approved. Ik kon nu de pull request mergen:

<img width="925" alt="image" src="https://github.com/modous/Todo-challenge/assets/34092733/dca35dd2-f86a-4c39-88cc-51d9d8dcbfae">

## Pull request Feature/18 Create the folder layout for the components 
>12-02-2024

Ik heb nadat ik een soort layout had gemaakt om te kijken of dit de goede structuur is die ze bij Move ook hanteren, nog een pul request gedaan. Die ziet er als volgt uit:

https://github.com/modous/Todo-challenge/pull/19

<img width="1327" alt="image" src="https://github.com/modous/Todo-challenge/assets/34092733/8d5bf2ee-fead-489b-a299-663712d262a3">

Ik heb echter feedback terug gekregen van een collega die mij de juiste structuur aanbood waarmee ik te werk zou kunnen gaan:

<img width="970" alt="image" src="https://github.com/modous/Todo-challenge/assets/34092733/0a769aca-66eb-416f-acdb-f9c8715ae60a">

Ik heb nog extra feedback gekregen wat ik kon fixen, hier een paar voorbeelden:

<img width="915" alt="image" src="https://github.com/modous/Todo-challenge/assets/34092733/64fcb1ad-d0b6-4513-b1ff-60cf0c6f3da9">

Nadat ik alle feedback geresolved heb heb ik weer een bericht gestuurd naar Montaga via slack die hem nu wel goedkeurde. Dus kon ik de pull request mergen:

<img width="939" alt="image" src="https://github.com/modous/Todo-challenge/assets/34092733/ccfa71b9-f88b-460b-89b8-b5b0a8eb06ec">


## Pull request Feature/7 fetch todo's from api endpoint 
>13-02-2024

Vandaag heb ik weer aan een ticket gewerkt en een pull request gedaan. Dit keer heb ik gewerkt aan het koppelen van de API met mijn project en het maken van de List component waarmee ik de lijst aan todo's laat zien. Zo ziet mijn pull request er uit:

<img width="1347" alt="image" src="https://github.com/modous/Todo-challenge/assets/34092733/fb5bbb7a-bfc2-488d-b37d-2a3f9249438e">

Montaga heb ik weer de link van deze pull request gestuurd en heeft deze weer bekeken en feedback op gegeven:

<img width="674" alt="image" src="https://github.com/modous/Todo-challenge/assets/34092733/11cbaa83-7fc9-4f50-a3bd-a6f838b86afd">


<img width="1154" alt="image" src="https://github.com/modous/Todo-challenge/assets/34092733/224bc9aa-167b-4f31-ac04-e7beede5c015">

Ik had een stray console.log in mijn page die weg kon. Maar ook gebruikte ik een manier van functies schrijven wat outdated en nu zelfs afgeraden wordt. Montaga vertelde mij toen wat de juiste manier was om dit te doen:

```typescript
interface MyComponentProps {
  // props
}

function MyComponent({props}: MyComponentProps) {
  // render logic 
}
```

Ik heb dit uiteindelijk toegepast en mijn code zag er toen zo uit:

```typescript
interface ListProps {
  data: TodoItem[];
};

function List({data}: ListProps){
  //This is the Empty state. If the array that i get from the Api is empty i return a paragraph
  if (data.length === 0) {
    return (
      <div className={Styles.emptyState}>
        <p>Create your first todo</p>
      </div>
    );
  }
```

Nadat ik alle comments had verwerkt kon ik de PR mergen na nog een approval:

<img width="342" alt="image" src="https://github.com/modous/Todo-challenge/assets/34092733/869e1f51-8c90-4d27-9533-0ecb372ba7dc">


## Pull request Feature/8 create todoListItem component
>21-02-2024

Voor deze pull request heb ik aan meerdere dingen gewerkt. Ik heb namelijk gewerkt aan het maken van de complete state, de juiste styling toegepast uit Figma, gebruik gemaakt van React classnames, De trash icon alleen laten zien wanneer je over de hele container hovered, toegevoegd dat je de tekst kan aanpassen en dat hij opslaat wanneer je op enter of tab drukt, dat je de edit cancelled wanneer je op escape drukt, gebruik gemaakt van een library om mijn icon op te halen en nog wat andere toepassingen. 

Hier is een link naar mijn Pull request: https://github.com/modous/Todo-challenge/pull/22

Zo ziet mijn PR er uit:

<img width="1297" alt="image" src="https://github.com/modous/Todo-challenge/assets/34092733/102c9e01-fe2a-4e5b-9c94-8e966c14b0f9">


Maar tijdens deze pull request heeft Jaer vaak tussendoor naar mijn code gekeken en mij persoonlijk feedback gegeven in plaats van via de PR. En daarom zal er weinig of zelfs geen feedback over zijn om in de PR te zetten.

## Pull request Feature/8 create button component
>23-02-2024

Ik had een pull request gedaan en die is weer door Montaga nagekeken. Ze heeft feedback op mijn code gegeven en dat heb ik ook toegepast. Zo ziet mijn pull request er uit: 

<img width="1307" alt="image" src="https://github.com/modous/Todo-challenge/assets/34092733/15d1fdbb-a5f1-4b1d-984a-20f30e749bda">

Hier een voorbeeld van de feedback die ik op mijn code gekregen heb:

<img width="997" alt="image" src="https://github.com/modous/Todo-challenge/assets/34092733/968637ed-7828-47f1-8e49-ce4eb9ab3bd5">

Nadat ik de code heb aangepast heb ik op "resolve conversation" kunnen drukken en ben ik zo elke feedback langsgegaan. Nadat ik alles heb toegepast heb ik Montaga weer de PR laten nalopen en kon daarna mergen.




# Testen

## Lighthouse test

Ik heb een lighthouse test gedaan op mijn applicatie en dit kwam er uit: 

<img width="452" alt="image" src="https://github.com/modous/Todo-challenge/assets/34092733/61244e48-f051-43cf-8bbe-51304d45588b">

Hier een in dept van mijn performance:

<img width="458" alt="image" src="https://github.com/modous/Todo-challenge/assets/34092733/500aaf66-c954-4e6c-9a7a-ec3941c2f800">

Zoals je ziet is mijn total blocking time erg matig met een tijd van 2.530ms. 

Dit zijn de problemen dit hij ondervond:

<img width="452" alt="image" src="https://github.com/modous/Todo-challenge/assets/34092733/a18dc4ab-bcbc-45f2-ae3d-1c42b2b6b13f">

Grotendeels komt dus door de libraries die ik gebruik om mijn code te laten werken. Ook gebruik ik nu veel client side wat ook nodig is. Wat ik wel nog ga doen is het optimistische UI implementeren waardoor de code geladen wordt voordat hij alle checks uitvoert. 

<img width="453" alt="image" src="https://github.com/modous/Todo-challenge/assets/34092733/8c940113-d5f3-4d87-96f8-661ef6036222">

voor accessibility heb ik alleen geen label toegevoegd aan mijn checkbox waardoor screenreaders niet goed kunnen weten wat het element is. Ik heb deze toegevoegd en kreeg toen wel een score van 100%:

<img width="463" alt="image" src="https://github.com/modous/Todo-challenge/assets/34092733/2ca80af7-a66a-4473-a6a2-3ebff7fad9e1">

 

## Browser test

Ik heb mijn applicatie in meerdere browsers getest. Op elke browser ziet mijn applicatie er hetzelfde uit door de reset file die ik heb geïmplementeerd en ook doet mijn applicatie het op de browsers die ik hieronder getest heb:

Safari:

<img width="1276" alt="image" src="https://github.com/modous/Todo-challenge/assets/34092733/7728e34a-598a-466e-8531-61b39ef3c00f">


Chrome:

<img width="985" alt="image" src="https://github.com/modous/Todo-challenge/assets/34092733/967cf743-3b1e-49d5-83fc-f3b3d507b8f9">

Opera gx:

<img width="1331" alt="image" src="https://github.com/modous/Todo-challenge/assets/34092733/d0240116-b5cc-4d54-bab4-d649b5757ec7">


## Pull requests

Ik heb mijn buddy en andere collega's in het web development team mijn werk laten nachecken met behulp van pull requests. Door ze mijn applicatie te laten testen en de code te checken kreeg ik veel feedback terug die ik moest fixen. Na het fixen van deze comments en ze het weer te laten testen kon ik gaan mergen.

Hier een voorbeeld van een pull request met comments van Montaga: 

<img width="1310" alt="image" src="https://github.com/modous/Todo-challenge/assets/34092733/cf2ec305-2f1b-4eda-b52b-8437fc974902">


Hier de lijst met pull requests:

https://github.com/modous/Todo-challenge/pulls?q=is%3Apr+is%3Aclosed



## Unit test
>20-03-2024

Voor het maken van de unit tests heb ik eerst een cursus over Jest gevolgd die stap voor stap uitlegt wat Jest is en wat het doet. Je kan hiermee verschillende tests uitvoeren zoals API tests of Database tests maar Ik ga Jest gebruiken om een unit test uit te voeren in mijn code.

Dit is de cursus die mijn begeleider met mij heeft gedeeld: https://testautomationu.applitools.com/jest-testing-tutorial/chapter4.html

Ik begonnen met het installeren van alle packages en dependencies van Jest en heb daarna een utils map aangemaakt waar alle functies + tests in gaan:

<img width="256" alt="image" src="https://github.com/modous/Todo-challenge/assets/34092733/2f9d8d58-058f-4a2f-b228-c3a10ca4e6aa">

ik ben daarna eerst begonnen met het maken van de update todo test. Hiervoor heb ik eerst een update-todos.tsx file aangemaakt en daar de functie in gestopt. Hierin heb ik 3 argumenten meegegeven. Waarna ik op zoek ben gegaan naar de id en als de id kleiner dan 0 is dan krijg je een error terug. 

```typescript
export function updateTodos(
  prevTodos: ITodoItem[],
  id: number,
  state: Partial<ITodoItem>
) {
  const index = prevTodos.findIndex((todo) => todo.id === id);

  if (index < 0) {
    throw Error(`Could not find todo with ID: ${id}`);
  }

  const todos = [...prevTodos];
  todos[index] = { ...todos[index], ...state };

  return todos;
}
```
verder maak ik een copy van de prevTodos waar ik de index in stop en de geupdate data in de todos variabele zet.


In de updateTodos.spec.tsx file komt mijn tests. Zo ziet hij er uit:

```typescript
const { updateTodos } = require("./update-todos");

describe("test if the todos update correctly", () => {
  test("update todo with matching id", () => {
    //maak een fake array met objecten er in
    const prevTodos = [
      { id: 1, title: "Todo 1", completed: false },
      { id: 2, title: "Todo 2", completed: true },
      { id: 3, title: "Todo 3", completed: false },
    ];

    //maak 2 nieuwe variabele waar je de content van de items in de array wijzigt
    const id = 3;
    const state = { title: "Updated Todo", completed: true };

    //de test die de functie uitvoert en vergelijkt of de ID en completed klopt
    expect(updateTodos(prevTodos, id, state)).toEqual([
      { id: 1, title: "Todo 1", completed: false },
      { id: 2, title: "Todo 2", completed: true },
      { id: 3, title: "Updated Todo", completed: true },
    ]);
  });
  test("todo update when wrong ID", () => {
    const prevTodos = [
      { id: 1, title: "Todo 1", completed: false },
      { id: 2, title: "Todo 2", completed: true },
      { id: 3, title: "Todo 3", completed: false },
    ];

    const id = -1;
    const state = { title: "Updated Todo", completed: true };

    expect(() => updateTodos(prevTodos, id, state)).toThrow(
      "Could not find todo with ID: -1"
    );
  });
});
```

Eerst importeer ik de functie in de file door require te gebruiken. Hierna maak ik een describe waar ik in zet wat er in het algemeen getest gaat worden met daarin "test" waar de specifieke text in staat en gebeurd. Zo ziet de test eruit die je terugkrijgt:

Je krijgt eerst te zien wat er fout gaat en wat dus de test niet slaagt:

<img width="897" alt="image" src="https://github.com/modous/Todo-challenge/assets/34092733/69a532f6-2f2a-452b-923c-e25140ddaa65">

Daarna krijg je een soort overzicht van welke tests er wel zijn geslaagd(in dit geval de rest van de tests passed):

<img width="756" alt="image" src="https://github.com/modous/Todo-challenge/assets/34092733/70da92a5-6cac-4495-ab18-99dbc6c1f446">

Wat er in deze test fout ging was dat in mijn deleteTodo functie ik de todos returnde en niet de newTodos die dus de de todos laat zien met de verwijderde item. nadat ik dit heb kunnen fixen kreeg ik te zien dat alle tests slaagde:

<img width="751" alt="image" src="https://github.com/modous/Todo-challenge/assets/34092733/b09ab581-558b-4e96-b78b-f92b6be8656a">


