# Управление GitHub через Terraform

Проект для практической работы № 13. Первый этап создаёт публичный devops-terraform-lab с README и Issues. В итоговой конфигурации также заданы защита main, коллаборатор с правом записи и webhook для issues и pull_request. В опубликованной версии active = false. Для проверки доставок задайте active = true и примените проверенный план, затем верните false через новый план.

## Подготовка

Понадобятся Terraform от 1.6, Git и провайдер integrations/github 6.7.5. В GitHub включите приватность email и выберите main для новых репозиториев. Для коммитов используйте noreply.

Для нового стенда имя должно быть свободно. Клонирование кода не восстанавливает состояние Terraform. Для существующего стенда верните исходный state или импортируйте каждый объект перед применением.

```bash
umask 077
# Только для новой установки
cp terraform.tfvars.example terraform.tfvars
```

Замените заглушки на логин владельца, логин согласившегося участника и HTTPS-адрес учебного канала. Добавляйте значения по мере объявления переменных. Используйте только тестовые данные. Канал доступен по ссылке.

## Запуск в Bash

Создайте в GitHub Settings → Developer settings краткосрочный Personal access token (classic) с public_repo. При чтении github_branch_protection через GraphQL в этом проекте GitHub также потребовал read:discussion или read:org. Без достаточных прав полный plan вернёт ошибку. Введите его при скрытом запросе.

```bash
read -rsp 'GitHub token: ' GITHUB_TOKEN
echo
export GITHUB_TOKEN
terraform init
terraform fmt -check
terraform validate
terraform plan -out=lab.tfplan
terraform show lab.tfplan
```

Сверьте владельца, имена ресурсов и все операции. При неожиданных изменениях остановитесь. После правок HCL пересоздайте план. Применяйте только проверенный план.

```bash
terraform apply lab.tfplan
terraform state list
terraform output repository_url
terraform plan -detailed-exitcode
echo $?
unset GITHUB_TOKEN
```

Код 0 означает отсутствие изменений, 1 означает ошибку, 2 означает наличие изменений. После применения удалите использованный план. Храните state и tfvars в защищённом каталоге. В Git включайте lock-файл провайдера. После завершения работы отзовите ненужные токены.
