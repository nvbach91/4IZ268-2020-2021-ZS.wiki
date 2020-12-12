# Postup pro odevzdání pomocí drag and drop na GitHubu pro SP2
- V návodu se vyskytují placeholdery:
  - `<USERNAME>` nahraďte svým GitHub `username`
  - `<XNAME>` nahraďte svým školním `xname`

## Postup
- Vytvořte si strukturu složek `./www/<XNAME>/sp2` a zdrojové kódy projektu mějte ve složce `sp2`
  - složku `sp2` budete nahrávat na server `eso.vse.cz`, tak aby Vaše práce byla dostupná jako http://eso.vse.cz/~xname/sp2, složku `www` budete nahrávat do Pull Requestu
  - před nahráním se ujistěte, že máte komprimované a zmenšené obrázky, pokud je v projektu používáte
  - v projektu nepoužívejte stažené knihovny, pouze knihovny přes odkaz z CDN
  - pokud používáte frameworky jako React, Angular, tak je potřeba odevzdat zdrojové kódy, ne build
- Zajděte na domovskou stránku tohoto repozitáře https://github.com/nvbach91/4IZ268-2020-2021-ZS
- Klikněte na `Upload files`
- Přetáhněte celou složku `www` na nahrávací plochu
- Ověřte si, že se nahrály všechy potřebné soubory
- Do `Commit change message` doplňte `<XNAME>-sp2`
- Do description doplňte odkaz na Vaši aplikaci (na serveru eso)
- Vyberte možnost `Create a new branch for this commit and start a pull request`
- Do názvu branch napište `<XNAME>-sp2`

![image](https://user-images.githubusercontent.com/20724910/69884079-16eb2800-12d7-11ea-96ea-bb562f7eedc8.png)

- Klikněte na `Propose changes`
- Na další stránce si prohlídněte nahrané soubory
- V pravém panelu přidejte do `Reviewers` vyučujícího (nvbach91)
- Dále klikněte na `Create pull request`

![image](https://user-images.githubusercontent.com/20724910/69884226-a5f84000-12d7-11ea-8558-92bd73a41f32.png)

- Poté bude práce řádně odevzdána a již nemusíte vyučujícího oznamovat. Veškeré komunikace týkající se SP2 mezi vyučujícím a studentem budou probíhat v rámci tohoto Pull requestu.

## Průběh opravy 
- Vyučující bude psát komentáře přímo do zdrojového kódu v rámci Pull Requestu po oznámení studenta nebo 24h před zahájením obhajoby projektu
- Sledujte průběh opravy a případně zareagujte na podněty vyučujícího

## Pokračování ve vývoji a odevzdání dalších verzí nebo oprav
- Další změny ve Vašem projektu je potřeba odevzdat stejným způsobem, ale už si nebudete vytvářet nové branche (na začátku), a budete nahrávat nové verze práce přímo do Vámi vytvořené branche. 
- **Postup**: Na domovské stránce repozitáře si vyberete svou branch a nahrajete si novou verzi práce kliknutím na `Upload files`

![image](https://user-images.githubusercontent.com/20724910/69884416-9cbba300-12d8-11ea-8c61-79940c045b34.png)

![image](https://user-images.githubusercontent.com/20724910/69884453-c5439d00-12d8-11ea-93e7-add757c179bb.png)

## Výmaz existujících souborů v branchi
1. vyberte svou branch
1. otevřete soubor, který má být smazán
1. klikněte na ikonu koše
1. vyplňte důvod mazání
1. vyberte možnost `commit directly to the student-<xname> branch`
1. klikněte na `Commit changes`

![image](https://user-images.githubusercontent.com/20724910/70870967-41f19f00-1f9a-11ea-9e36-b4699d7a39b6.png)
