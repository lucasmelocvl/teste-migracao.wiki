Welcome to the teste-migracao wiki!

1. Precisa rodar migration tem novas tabelas  e seeds
````
php artisan migrate
php artisan db:seed --class=ReportDefaultModelsSeeder --force
````
2. tambem instalar as depenencias do composer  
```
composer install --ignore-platform-req=php --ignore-platform-req=ext-zip

composer require phpoffice/phpspreadsheet:1.18 --ignore-platform-reqs

php artisan vendor:publish --provider="Maatwebsite\Excel\ExcelServiceProvider" --tag=config

composer update --ignore-platform-reqs

composer update
```
4. Para criar novos relatorios acesse http://{urlPath}/admin/report_admin [Tutorial novo modelo ](https://app.tango.us/app/workflow/Managing-and-Customizing-Templates-in-Administra--o-6efc22d21a5548d19c1ff0221b729ec3)
5. Apos criar novos relatorios podem ser atribuidos a empresa na mesma URL da criacao mas na tab empresas [Tutorial adicionar modelo na empresa](https://app.tango.us/app/workflow/Navigating-and-Managing-Reports-in-Empresas-b73c6fee03e24886b1052d04030b87bd)
6. Para gerar novo relatorio pode ser rodado pelo job php artisan closing_report:companies (pelo job sera rodado para as empresas que estejam com a coluna closing_report true)
7. Tambem podem ser criados pelo http://{urlPath}admin/generate_report, para esta opcao sempre sera criado pra empresa caso nao seja enviado nenhum parametro company_id 
8. Foi criado uma nova opcao nas empresas para ativar o fechamento automatico [Tutorial configuracoes empresa](https://app.tango.us/app/workflow/Configuring-Report-Settings-and-Saving-Changes-ded862fb4ee3468f8c56e32e50ac178f)
9. Como RH pode verificar os ultimos 6 relatorios gerados [Tutorial RH](https://app.tango.us/app/workflow/Navigating-to-Reports-and-selecting-the-specific-report-timeframe-2be8b1740ef547efad00260dca4f1ff1)
