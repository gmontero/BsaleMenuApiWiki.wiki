# GET menu

* GET ```/v1/menu/:id.json``` retornará un menu específico.

Los ids disponibles son: 

* bs_mnu_main
* bs_mnu_documents
* bs_mnu_shipping
* bs_mnu_stock
* bs_mnu_reports
* bs_mnu_online_store

## Ejemplos

* GET ```/v1/menu/bs_mnu_main.json```

### Respuesta

```json
{
    "code": 200,
    "data": [
        {
            "text": "Documentos",
            "href": "/documents",
            "submenu": []
        },
        {
            "text": "Despacho",
            "href": "/documents/shipping",
            "submenu": []
        },
        {
            "text": "Punto de Venta",
            "href": "/mobile",
            "submenu": []
        },
        {
            "text": "Stock",
            "href": "/admin/stock",
            "submenu": []
        },
        {
            "text": "Reportes",
            "href": "/reports",
            "submenu": []
        }
    ]
}
```


* GET ```/v1/menu/bs_mnu_stock.json```

### Respuesta

```json
{
    "code": 200,
    "data": [
        {
            "text": "Recepcion",
            "href": "/admin/stock/add_stock",
            "submenu": []
        },
        {
            "text": "Consumo",
            "href": "/admin/stock/consumption",
            "submenu": []
        },
        {
            "text": "Inventario",
            "href": "/admin/stock/inventory",
            "submenu": []
        },
        {
            "text": "Stock Critico",
            "href": "",
            "submenu": [
                {
                    "text": "Configuracion",
                    "href": "/admin/config/critic_stock"
                },
                {
                    "text": "Dias de Stock",
                    "href": "/admin/stock/critic"
                },
                {
                    "text": "Importar",
                    "href": "/admin/imports/critic_stock"
                }
            ]
        },
        {
            "text": "Stock Actual",
            "href": "/reports/stock",
            "submenu": []
        },
        {
            "text": "Importar",
            "href": "/admin/import/stock",
            "submenu": []
        },
        {
            "text": "Actualizar",
            "href": "",
            "submenu": [
                {
                    "text": "Costos",
                    "href": "/admin/stock/cost_update"
                },
                {
                    "text": "Costos (Masivo)",
                    "href": "/admin/imports/cost"
                },
                {
                    "text": "Recepcion",
                    "href": "/admin/stock/edit_reception"
                },
                {
                    "text": "Stock",
                    "href": "/admin/stock/update_stock"
                }
            ]
        },
        {
            "text": "Volver a Maestros",
            "href": "/admin/maes",
            "submenu": []
        }
    ]
}
```

# GET el dominio del dueño de una ruta de menú

* GET ```/v1/menu/owner/:id.json``` 

Los ids disponibles son: 

* bsale
* market
* loyalty
* document
* dte

## Ejemplos

* GET ```/v1/menu/owner/market.json```

### Respuesta

```json
{
   "code": 200,
   "data": {
       "domain": "https://landing.bsalemarket.com"
   }
}
```


# DELETE cache del menu

* DELETE ```/v1/menu/cache/:id.json``` eliminara la version en cache asociada al menu.

Los ids disponibles son: 

* bs_mnu_main
* bs_mnu_documents
* bs_mnu_shipping
* bs_mnu_stock
* bs_mnu_reports
* bs_mnu_online_store

### Parámetros

* **for_cpn**, permite eliminar el cache asociado a todos los usuarios de la empresa de un menu en particular. Para aplicar esta opción envía 1.

### Ejemplos

* DELETE ```/v1/menu/cache/bs_mnu_reports```

### Respuesta
```json
{
    "code": 200,
    "data": {
        "success": true
    }
}
```

# DELETE cache de todos los menus de una empresa

* DELETE ```/v1/menu/cache/all.json?cpn=CPN_ID``` eliminara la version en cache.

### Parámetros

* **cpn_id**, Enviar el cpn asociado a la empresa.

### Ejemplos

* DELETE ```/v1/menu/cache/all.json?cpn=2```

### Respuesta
```json
{
    "code": 200,
    "data": {
        "success": true
    }
}
```