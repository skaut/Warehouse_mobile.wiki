Přihlašovací stránka je vytvořena tak, aby bylo možné ji použít i v jiných aplikacích. Zde je popis její integrace.


**Existují dvě varianty integrace loginu:**
* A) Využít čistě login request a login request parser (málo souborů).
* B) Využít proces přihlášení skládající se z login requestu, userDetail requestu a userRoleAll requestu + parsování odpovědí (podstatně více souborů).

**Obě varianty:**
V WarehouseMobileApp/app/app.module.ts přidat do imports NativeScriptFormsModule (pro login page) a HttpClientModule pro Http requesty + případně NativeScriptRouterModule a NativeScriptRouterModule.forRoot(routes - vlastní pole možných cest v app.routing.ts) pro navigaci.

Aplikace používá knihovnu https://github.com/mkloubert/nativescript-xmlobjects, která je potřeba nainstalovat.

**Varianta A (doporučuji kopírovat včetně importů a na konci odstranit nepoužité):**
1. Z WarehouseMobileApp/app/entities/user/ - ze souboru user.service.ts metody login() a buildLoginBody()
2. Z WarehouseMobileApp/app/entities/user/ - ze souboru user.ts
3. Z WarehouseMobileApp/app/soap/responseParsers/ - ze souboru responseParsers.ts funkci parseLoginResponse()
4. Z WarehouseMobileApp/app/utils/ - soubor enums.ts (nebo reagovat v parseLoginResponse jinak, nez výsledkovým enumem)
5. Z WarehouseMobileApp/app/ - soubor constants.ts (s tím, že většina constant nebude potřeba)

Volitelně 6. pro vizuál login page zkopírovat vše z WarehouseMobileApp/app/pages/login s tím, je potřeba upravit login.component.ts, aby nepoužíval funkce getUserDetail a getUserRoles + upravit cestu navigace na stránku, kterou chcete zobrazit po loginu. Jako poslední krok je potřeba zkopírovat některé classes z WarehouseMobileApp/app/app.css (pro zobrazení skautského loga na úvodní stránce je ještě potřeba ze složek v App_Resources zkopírovat soubory login_logo.png). 

**Varianta B (doporučuji kopírovat včetně importů a na konci odstranit nepoužité):**
1. Zkopírovat vše z WarehouseMobileApp/app/entities/
2. Zkopírovat vše z WarehouseMobileApp/app/pages/login/ (a nahradit cestu v routeru na vaši další stránku).
3. Zkopírovat vše z WarehouseMobileApp/app/soap/
4. Zkopírovat enums.ts a functions.ts z WarehouseMobileApp/app/utils/
5. Zkopírovat soubor WarehouseMobileApp/app/constants.ts (některé konstanty bude nejspíš možné odstranit).
6. Přidat do WarehouseMobileApp/app/app.module.ts providers: [UserRoleAllResult]
7. Většinu tříd z WarehouseMobileApp/app/app.css
8. Z App_Resources ze všech složek login_logo.png

S tím, že se tímto nastavením je současná situace taková, že po kliknutí na login button proběhne sequence requestů pro login, userDetail a UserRolesAll (nutné pro práci s uživatelem (alespoň v material agendě)). Výsledná situace po parsování je taková, že potřebná userDetail data + token jsou uložena v AppSettings. Výsledek UserRolesAll je prozatím pouze ve fieldu UserRoles objectu userRoleAllResult (ten je přístupný, ze všech stránek, kde se injectne, protože je uveden v providers v app.module.ts). **V tuhle chvíli jsou vyfiltrované jen role s přístupem k majetkové agendě, pro cizí účely je potřeba tenhle filtr odstranit v metodě getUserRoles() v login.component.ts.**

## Nastavení APP ID
* Testovací skautIS appId: cd5f12c7-4fde-481a-9fbb-b167b1d33152
* Ostrá verze skautIS appId: