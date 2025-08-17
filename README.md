# Домашнее задание к занятию 21.12 Troubleshooting - Падеев Василий

![answer]()
[]()

### Цель задания

Устранить неисправности при деплое приложения.

### Чеклист готовности к домашнему заданию

1. Кластер K8s.

### Задание. При деплое приложение web-consumer не может подключиться к auth-db. Необходимо это исправить

1. Установить приложение по команде:
```shell
kubectl apply -f https://raw.githubusercontent.com/netology-code/kuber-homeworks/main/3.5/files/task.yaml
```
2. Выявить проблему и описать.
3. Исправить проблему, описать, что сделано.
4. Продемонстрировать, что проблема решена.


### Решение:

При первом запуске приложения видно, что отсутствуют необходимые namespace:  
![answer1](https://github.com/Vasiliy-Ser/kubernetes_troubleshooting_21.12/blob/895e8ae3e59baf8f7789de9086c826ccd9ecbcaa/png/1.png)  
После создания namespace, приложение запускается, поды в состоянии run:  
![answer2](https://github.com/Vasiliy-Ser/kubernetes_troubleshooting_21.12/blob/895e8ae3e59baf8f7789de9086c826ccd9ecbcaa/png/2.png)  
Проверим логи подов:  
![answer3](https://github.com/Vasiliy-Ser/kubernetes_troubleshooting_21.12/blob/895e8ae3e59baf8f7789de9086c826ccd9ecbcaa/png/3.png)  
![answer4](https://github.com/Vasiliy-Ser/kubernetes_troubleshooting_21.12/blob/895e8ae3e59baf8f7789de9086c826ccd9ecbcaa/png/4.png)  
![answer5](https://github.com/Vasiliy-Ser/kubernetes_troubleshooting_21.12/blob/895e8ae3e59baf8f7789de9086c826ccd9ecbcaa/png/5.png)  
Поды namespace web работают с ошибкой ``` MountVolume.SetUp failed for volume "kube-api-access-hsrwm" : failed to sync configmap cache: timed out waiting for the condition  ``` это ошибка при подключении сервис-аккаунта. Сейчас команда в контейнере web-consumer вызова сервиса такая:  
``` 
curl auth-db
``` 
которая говорит о том, что не может найти сервис auth-db в namespace web.  
Изменим команду:  
``` 
auth-db.data.svc.cluster.local
```   
Скачаем, внесем исправления в [task](https://github.com/Vasiliy-Ser/kubernetes_troubleshooting_21.12/blob/895e8ae3e59baf8f7789de9086c826ccd9ecbcaa/src/task.yaml)
и обновим приложение:  
![answer6](https://github.com/Vasiliy-Ser/kubernetes_troubleshooting_21.12/blob/895e8ae3e59baf8f7789de9086c826ccd9ecbcaa/png/6.png)  
![answer7](https://github.com/Vasiliy-Ser/kubernetes_troubleshooting_21.12/blob/895e8ae3e59baf8f7789de9086c826ccd9ecbcaa/png/7.png)  
Приложение работает, ошибок нет:
![answer8](https://github.com/Vasiliy-Ser/kubernetes_troubleshooting_21.12/blob/895e8ae3e59baf8f7789de9086c826ccd9ecbcaa/png/8.png)  
![answer9](https://github.com/Vasiliy-Ser/kubernetes_troubleshooting_21.12/blob/895e8ae3e59baf8f7789de9086c826ccd9ecbcaa/png/9.png)  
![answer10](https://github.com/Vasiliy-Ser/kubernetes_troubleshooting_21.12/blob/895e8ae3e59baf8f7789de9086c826ccd9ecbcaa/png/10.png)  

### Правила приёма работы

1. Домашняя работа оформляется в своём Git-репозитории в файле README.md. Выполненное домашнее задание пришлите ссылкой на .md-файл в вашем репозитории.
2. Файл README.md должен содержать скриншоты вывода необходимых команд, а также скриншоты результатов.
3. Репозиторий должен содержать тексты манифестов или ссылки на них в файле README.md.
