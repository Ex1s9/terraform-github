# Практическая работа №13 · Terraform и GitHub

Terraform создаёт учебный публичный репозиторий `devops-terraform-lab`, защищает ветку `main` и настраивает webhook. Работа запускается на macOS. Нужны Terraform 1.6 или новее, Git, доступ к GitHub и персональный токен GitHub с областью `public_repo`.

Для нового развёртывания имя репозитория должно быть свободно. Для уже созданных ресурсов используйте исходный локальный state или импортируйте каждый объект отдельно.

```zsh
umask 077
cp terraform.tfvars.example terraform.tfvars
nano terraform.tfvars
read -rs 'GITHUB_TOKEN?GitHub token: '
printf '\n'
export GITHUB_TOKEN
terraform init
terraform fmt
terraform validate
terraform plan -out=lab.tfplan
terraform show lab.tfplan
```

Заполните переменные, для которых в рабочем каталоге есть объявления в `.tf`. В начальной конфигурации оставьте в `terraform.tfvars` только `github_owner`. Если план содержит ожидаемые действия и затрагивает только учебные ресурсы, выполните `terraform apply lab.tfplan`. Проверку доставки событий проводите в GitHub, в журнале Recent Deliveries.

Файл `.terraform.lock.hcl` хранится в Git. Токен, рабочий `terraform.tfvars`, state и сохранённые планы держите локально. Полный порядок выполнения для подготовленного на диске проекта находится в `lab-steps/План.md`.
