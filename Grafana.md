# Домашнее задание к занятию 14 «Средство визуализации Grafana»

### Задание 1
### Используя директорию [help](https://github.com/netology-code/mnt-homeworks/blob/MNT-video/10-monitoring-03-grafana/help) внутри этого домашнего задания, запустите связку prometheus-grafana.  

запускаю связку prometheus - grafana   

![](pictures/Pasted%20image%2020260429161234.png)
![](pictures/Pasted%20image%2020260429161301.png)
![](pictures/Pasted%20image%2020260429161318.png)  

### Зайдите в веб-интерфейс grafana, используя авторизационные данные, указанные в манифесте docker-compose.  
![](pictures/Pasted%20image%2020260429161521.png)  

### Подключите поднятый вами prometheus, как источник данных. 
![](pictures/Pasted%20image%2020260429161948.png)  
![](pictures/Pasted%20image%2020260429162112.png)  

### Задание 2

Изучите самостоятельно ресурсы:

PromQL tutorial for beginners and humans.

Understanding Machine CPU usage.

Introduction to PromQL, the Prometheus query language.

Создайте Dashboard и в ней создайте Panels:

- утилизация CPU для nodeexporter (в процентах, 100-idle);
- CPULA 1/5/15;
- количество свободной оперативной памяти;
- количество места на файловой системе.

Для решения этого задания приведите promql-запросы для выдачи этих метрик, а также скриншот получившейся Dashboard.

### Выполнение задания 2:

![](pictures/Pasted%20image%2020260429163000.png)  
![](pictures/Pasted%20image%2020260429163312.png)  

### CPU utilization (%)
100 - (avg by (instance) (rate(node_cpu_seconds_total{mode="idle"}[5m])) * 100)  

**Что измеряет:**
- процент загрузки CPU

**Как считается:**
- берётся время простоя CPU (`idle`)
- считается его скорость изменения (`rate`)
- затем вычитается из 100%

**Смысл:**
- показывает, сколько CPU реально используется системой
- чем выше значение — тем сильнее нагрузка  

### RAM usage (% свободной памяти)
  
(node_memory_MemAvailable_bytes / node_memory_MemTotal_bytes) * 100  

**Что измеряет:**
- процент доступной (свободной) оперативной памяти

**Как считается:**
- берётся доступная память (MemAvailable)
- делится на общий объём RAM (MemTotal)
- переводится в проценты

**Смысл:**
- показывает, сколько памяти ещё можно использовать
- учитывает кеши и буферы (реально полезная метрика) 

### Disk free space (в байтах)
  
node_filesystem_avail_bytes{fstype!~"tmpfs|overlay"}  

**Что измеряет:**
- сколько свободного места осталось на диске (в байтах)

**Фильтр:**
- исключает виртуальные файловые системы (`tmpfs`, `overlay`)

**Смысл:**
- показывает реальный свободный объём диска на хосте
- используется для контроля заполнения диска

### Disk free space (%)
  
(node_filesystem_avail_bytes{fstype!~"tmpfs|overlay"} / node_filesystem_size_bytes) * 100  

**Что измеряет:**
- процент свободного места на диске

**Как считается:**
- свободное место / общий размер диска × 100%

**Смысл:**
- показывает, насколько диск заполнен в процентах
- удобно для алертов (например, <10% свободно)

![](pictures/Pasted%20image%2020260429164552.png)  
![](pictures/Pasted%20image%2020260429170109.png)  
![](pictures/Pasted%20image%2020260429170118.png)    

### Задание 3  

Создайте для каждой Dashboard подходящее правило alert — можно обратиться к первой лекции в блоке «Мониторинг». 

#### CPU:
![](pictures/Pasted%20image%2020260429172710.png)  
  
(node_filesystem_avail_bytes{fstype!~"tmpfs|overlay"} / node_filesystem_size_bytes) * 100  

**Что измеряет:**
- процент свободного места на диске

**Как считается:**
- свободное место / общий размер диска × 100%

**Смысл:**
- показывает, насколько диск заполнен в процентах
- удобно для алертов (например, <10% свободно)

![](pictures/Pasted%20image%2020260429164552.png)  
![](pictures/Pasted%20image%2020260429170109.png)  
![](pictures/Pasted%20image%2020260429170118.png)    

### Задание 3  

Создайте для каждой Dashboard подходящее правило alert — можно обратиться к первой лекции в блоке «Мониторинг». 

#### CPU:
![](pictures/Pasted%20image%2020260429172710.png)  
  
100 - (avg by (instance) (rate(node_cpu_seconds_total{mode="idle"}[5m])) * 100) > 80  
### А дальше Графана умерла!   
```commandline
The resource at 
"http://localhost:3000/public/fonts/roboto/RxZJdnzeo3R5zSexge8UUVtXRa8TVwTICgirnJhmVJw.woff2" preloaded with link preload was not used within a few seconds. Make sure all attributes of the preload tag are set correctly. new-dashboard-copy Uncaught TypeError:
 can't access property "_enableAlert", n.panelCtrl is
  undefined onAddAlert AlertTab.tsx:106 React 23 link
   ReactContainer.tsx:72 Angular 25 value app.ts:171 zl43
    index.ts:12 Webpack 4

```

### Перезапуск не помог
![](pictures/Pasted%20image%2020260429180009.png)

### перезапуск всего тоже не помог
![](pictures/Pasted%20image%2020260429180040.png)  

#### Полное удаление! 
![](pictures/Pasted%20image%2020260429181022.png)  

### заново созданная cpu метрика с alert больше 80 %
![](pictures/Pasted%20image%2020260429210049.png)  

RAM выставил 2 предупреждения на 70 и 95 процентов забитости
![](pictures/Pasted%20image%2020260429210430.png)  

на место на диске, если свободно меньше 10 гб
![](pictures/Pasted%20image%2020260429210706.png)  

#### Задание 4

Содержимое json лежит в проекте в `Grafana/listing.json`

Вот копия:

```json
{
  "annotations": {
    "list": [
      {
        "builtIn": 1,
        "datasource": "-- Grafana --",
        "enable": true,
        "hide": true,
        "iconColor": "rgba(0, 211, 255, 1)",
        "name": "Annotations & Alerts",
        "type": "dashboard"
      }
    ]
  },
  "editable": true,
  "gnetId": null,
  "graphTooltip": 0,
  "id": null,
  "links": [],
  "panels": [
    {
      "alert": {
        "alertRuleTags": {},
        "conditions": [
          {
            "evaluator": {
              "params": [10],
              "type": "lt"
            },
            "operator": {
              "type": "and"
            },
            "query": {
              "params": ["A", "5m", "now"]
            },
            "reducer": {
              "params": [],
              "type": "avg"
            },
            "type": "query"
          }
        ],
        "executionErrorState": "alerting",
        "for": "5m",
        "frequency": "1m",
        "handler": 1,
        "name": "Disk free space (в байтах) alert",
        "noDataState": "no_data",
        "notifications": []
      },
      "aliasColors": {},
      "bars": false,
      "dashLength": 10,
      "dashes": false,
      "datasource": null,
      "fieldConfig": {
        "defaults": {
          "custom": {}
        },
        "overrides": []
      },
      "fill": 1,
      "fillGradient": 0,
      "gridPos": {
        "h": 8,
        "w": 12,
        "x": 0,
        "y": 0
      },
      "hiddenSeries": false,
      "id": 6,
      "legend": {
        "avg": false,
        "current": false,
        "max": false,
        "min": false,
        "show": true,
        "total": false,
        "values": false
      },
      "lines": true,
      "linewidth": 1,
      "nullPointMode": "null",
      "options": {
        "alertThreshold": true
      },
      "percentage": false,
      "pluginVersion": "7.4.0",
      "pointradius": 2,
      "points": false,
      "renderer": "flot",
      "seriesOverrides": [],
      "spaceLength": 10,
      "stack": false,
      "steppedLine": false,
      "targets": [
        {
          "expr": "node_filesystem_avail_bytes{fstype!~\"tmpfs|overlay\"}",
          "interval": "",
          "legendFormat": "",
          "refId": "A"
        }
      ],
      "thresholds": [
        {
          "colorMode": "critical",
          "fill": true,
          "line": true,
          "op": "lt",
          "value": 10,
          "visible": true
        }
      ],
      "timeRegions": [],
      "title": "Disk free space (в байтах)",
      "tooltip": {
        "shared": true,
        "sort": 0,
        "value_type": "individual"
      },
      "type": "graph",
      "xaxis": {
        "buckets": null,
        "mode": "time",
        "name": null,
        "show": true,
        "values": []
      },
      "yaxes": [
        {
          "format": "short",
          "label": null,
          "logBase": 1,
          "max": null,
          "min": null,
          "show": true
        },
        {
          "format": "short",
          "label": null,
          "logBase": 1,
          "max": null,
          "min": null,
          "show": true
        }
      ],
      "yaxis": {
        "align": false,
        "alignLevel": null
      }
    },
    {
      "alert": {
        "alertRuleTags": {},
        "conditions": [
          {
            "evaluator": {
              "params": [70],
              "type": "gt"
            },
            "operator": {
              "type": "and"
            },
            "query": {
              "params": ["A", "5m", "now"]
            },
            "reducer": {
              "params": [],
              "type": "avg"
            },
            "type": "query"
          }
        ],
        "executionErrorState": "alerting",
        "for": "5m",
        "frequency": "1m",
        "handler": 1,
        "name": "RAM usage alert",
        "noDataState": "no_data",
        "notifications": []
      },
      "aliasColors": {},
      "bars": false,
      "dashLength": 10,
      "dashes": false,
      "datasource": null,
      "fieldConfig": {
        "defaults": {
          "custom": {}
        },
        "overrides": []
      },
      "fill": 1,
      "fillGradient": 0,
      "gridPos": {
        "h": 8,
        "w": 12,
        "x": 0,
        "y": 8
      },
      "hiddenSeries": false,
      "id": 4,
      "legend": {
        "avg": false,
        "current": false,
        "max": false,
        "min": false,
        "show": true,
        "total": false,
        "values": false
      },
      "lines": true,
      "linewidth": 1,
      "nullPointMode": "null",
      "options": {
        "alertThreshold": true
      },
      "percentage": false,
      "pluginVersion": "7.4.0",
      "pointradius": 2,
      "points": false,
      "renderer": "flot",
      "seriesOverrides": [],
      "spaceLength": 10,
      "stack": false,
      "steppedLine": false,
      "targets": [
        {
          "expr": "(node_memory_MemAvailable_bytes / node_memory_MemTotal_bytes) * 100",
          "interval": "",
          "legendFormat": "",
          "refId": "A"
        }
      ],
      "thresholds": [
        {
          "colorMode": "critical",
          "fill": true,
          "line": true,
          "op": "gt",
          "value": 70,
          "visible": true
        }
      ],
      "timeFrom": null,
      "timeRegions": [],
      "timeShift": null,
      "title": "RAM usage",
      "tooltip": {
        "shared": true,
        "sort": 0,
        "value_type": "individual"
      },
      "type": "graph",
      "xaxis": {
        "buckets": null,
        "mode": "time",
        "name": null,
        "show": true,
        "values": []
      },
      "yaxes": [
        {
          "format": "short",
          "label": null,
          "logBase": 1,
          "max": null,
          "min": null,
          "show": true
        },
        {
          "format": "short",
          "label": null,
          "logBase": 1,
          "max": null,
          "min": null,
          "show": true
        }
      ],
      "yaxis": {
        "align": false,
        "alignLevel": null
      }
    },
    {
      "alert": {
        "alertRuleTags": {},
        "conditions": [
          {
            "evaluator": {
              "params": [80],
              "type": "gt"
            },
            "operator": {
              "type": "and"
            },
            "query": {
              "params": ["A", "5m", "now"]
            },
            "reducer": {
              "params": [],
              "type": "avg"
            },
            "type": "query"
          }
        ],
        "executionErrorState": "alerting",
        "for": "5m",
        "frequency": "1m",
        "handler": 1,
        "name": "CPU utilization alert",
        "noDataState": "no_data",
        "notifications": []
      },
      "aliasColors": {},
      "bars": false,
      "dashLength": 10,
      "dashes": false,
      "datasource": null,
      "fieldConfig": {
        "defaults": {
          "custom": {}
        },
        "overrides": []
      },
      "fill": 1,
      "fillGradient": 0,
      "gridPos": {
        "h": 9,
        "w": 12,
        "x": 0,
        "y": 16
      },
      "hiddenSeries": false,
      "id": 2,
      "legend": {
        "avg": false,
        "current": false,
        "max": false,
        "min": false,
        "show": true,
        "total": false,
        "values": false
      },
      "lines": true,
      "linewidth": 1,
      "nullPointMode": "null",
      "options": {
        "alertThreshold": true
      },
      "percentage": false,
      "pluginVersion": "7.4.0",
      "pointradius": 2,
      "points": false,
      "renderer": "flot",
      "seriesOverrides": [],
      "spaceLength": 10,
      "stack": false,
      "steppedLine": false,
      "targets": [
        {
          "expr": "100 - (avg by (instance) (rate(node_cpu_seconds_total{mode=\"idle\"}[5m])) * 100)",
          "interval": "",
          "legendFormat": "",
          "refId": "A"
        }
      ],
      "thresholds": [
        {
          "colorMode": "critical",
          "fill": true,
          "line": true,
          "op": "gt",
          "value": 80,
          "visible": true
        }
      ],
      "timeFrom": null,
      "timeRegions": [],
      "timeShift": null,
      "title": "CPU utilization (%)",
      "tooltip": {
        "shared": true,
        "sort": 0,
        "value_type": "individual"
      },
      "type": "graph",
      "xaxis": {
        "buckets": null,
        "mode": "time",
        "name": null,
        "show": true,
        "values": []
      },
      "yaxes": [
        {
          "format": "short",
          "label": null,
          "logBase": 1,
          "max": null,
          "min": null,
          "show": true
        },
        {
          "format": "short",
          "label": null,
          "logBase": 1,
          "max": null,
          "min": null,
          "show": true
        }
      ],
      "yaxis": {
        "align": false,
        "alignLevel": null
      }
    }
  ],
  "schemaVersion": 27,
  "style": "dark",
  "tags": [],
  "templating": {
    "list": []
  },
  "time": {
    "from": "now-6h",
    "to": "now"
  },
  "timepicker": {},
  "timezone": "",
  "title": "New dashboard",
  "uid": null,
  "version": 0
}