# Учебные ресурсы GitHub в Terraform

Конфигурация задаёт репозиторий, защиту main, приглашение проверяющему и webhook.
Скопируйте `terraform.tfvars.example` в `terraform.tfvars` и заполните значения. Установите
токен с правами на управление собственным учебным репозиторием через переменную окружения
`GITHUB_TOKEN`. Выполните `terraform init`, `terraform plan -out=lab.tfplan` и
`terraform show lab.tfplan`. Примените просмотренный план командой `terraform apply lab.tfplan`.
Для нового репозитория выберите свободное имя. Для существующих объектов нужен исходный
state или корректный импорт ресурсов.
