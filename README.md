# Sistema-de-comercio-digital-E-Comerce-
#Desarrollo de un sistema integral para un hospital que gestione pacientes, médicos, citas y historiales clínicos. El  sistema debe permitir operaciones CRUD (Crear, Leer, Actualizar, Eliminar) y generar #reportes estadísticos.
# Sistema de comercio electrónico

#se importan las librerias 
import json
import uuid
from collections import Counter, defaultdict
from datetime import datetime, timedelta
from typing import Dict, List, Optional, Tuple

#Con la libreria json para guardar datos con respecto al sistema de comercion digital 

DATA_FILE = "sistemadecomercio_data.json"

# aqui se tiene en cuenta el iva colombiano 0.19 para asignarselo a los productos 
TAX_RATE = 0.19        


#  Utilidades
def gen_id(prefix: str) -> str:
    # aqui se asigna un prefijo con la variable prefix y uuid4 para que el usuario tenga datos unicos
     
    """Generar ID único corto con prefijo."""
    return f"{prefix}_{uuid.uuid4().hex[:8]}"

def now_iso() -> str:
    return datetime.now().isoformat()
 #  teniendo en cuenta la libreria json se usa para cargar datos de usuario con respecto al comercio digital 

def load_db() -> Dict:
    """Cargar datos desde JSON o crear estructura por defecto."""
    try:
        with open(DATA_FILE, "r", encoding="utf-8") as fh:
            return json.load(fh)
    except FileNotFoundError:
        return {
            "products": {},    # sku -> producto
            "customers": {},   # cid -> cliente
            "carts": {},       # cid -> carrito
            "orders": {},      # oid -> pedido
            "reviews": {},     # rid -> reseña
            "sales": [],       # lista de ventas para analytics
            "coupons": {},     # code -> cupón
        }

 # se le ordena al sistema de comercio digital atraves de variable save_db para que guarde los archivos en la base de datos json 
def save_db(db: Dict) -> None:
    """Guardar base de datos en archivo JSON."""
    with open(DATA_FILE, "w", encoding="utf-8") as fh:
        json.dump(db, fh, indent=2, ensure_ascii=False)


DB = load_db()


#
def create_product(
    sku: str,
    name: str,
    category: str,
    price: float,
    stock: int,
    description: str = "",
) -> bool:
    # con los productos ya registrados se le dice si es falso para que retorne si sku "id del producto" existe, de lo contrario se retorna verdadero
    """Registrar producto; retorna False si sku existe."""
    if sku in DB["products"]:
        return False
    DB["products"][sku] = {
        "sku": sku,
        "name": name,
        "category": category,
        "price": round(float(price), 2),
        "stock": int(stock),
        "description": description,
        "ratings": [],     # lista de ints 1-5
        "avg_rating": 0.0,
        "sold": 0,         # unidades vendidas
    }
    save_db(DB)
    return True

 # se lee el id del producto sku
def read_product(sku: str) -> Optional[Dict]:
    return DB["products"].get(sku)


def update_product(sku: str, **fields) -> bool:
    p = DB["products"].get(sku)
    if not p:
        return False
    if "price" in fields:
        p["price"] = round(float(fields.pop("price")), 2)
    if "stock" in fields:
        p["stock"] = int(fields.pop("stock"))
    p.update(fields)
    save_db(DB)
    return True

 #  se lee asigna una variable delete_product en caso de borrar producto 
def delete_product(sku: str) -> bool:
    if sku in DB["products"]:
        DB["products"].pop(sku)
        save_db(DB)
        return True
    return False

 #  se le aplica la variable apply_discount para aplicar descuento de un producto 
def apply_discount(sku: str, percent: Optional[float] = None,
                   fixed: Optional[float] = None) -> bool:
    """Aplicar descuento por porcentaje (por ejemplo 10) o valor fijo."""
    p = DB["products"].get(sku)
    if not p:
        return False
    if percent is not None:
        p["price"] = round(p["price"] * (1 - percent / 100.0), 2)
    if fixed is not None:
        p["price"] = round(max(0.0, p["price"] - fixed), 2)
    save_db(DB)
    return True

 # se aplica la variable search_products para buscar producto de acuerdo a la libreria json
def search_products(
    name: Optional[str] = None,
    category: Optional[str] = None,
    price_min: Optional[float] = None,
    price_max: Optional[float] = None,
) -> List[Dict]:
    """Buscar productos por subcadena en nombre, categoría y rango de precio."""
    res = []
    for p in DB["products"].values():
        if name and name.lower() not in p["name"].lower():
            continue
        if category and category.lower() != p["category"].lower():
            continue
        if price_min is not None and p["price"] < price_min:
            continue
        if price_max is not None and p["price"] > price_max:
            continue
        res.append(p)
    return res

 #  de acuerdo a libreria a json para filtrar productos 
def filter_products(
    available: Optional[bool] = None,
    min_rating: Optional[float] = None,
) -> List[Dict]:
    """Filtrar por disponibilidad (stock>0) y calificación mínima."""
    res = []
    for p in DB["products"].values():
        if available is not None:
            if available and p["stock"] <= 0:
                continue
            if not available and p["stock"] > 0:
                continue
        if min_rating is not None and p["avg_rating"] < min_rating:
            continue
        res.append(p)
    return res


# Clientes 
# atraves de la variable create customer para guardar datos del cliente deacuerdo a su id escrito 
def create_customer(cid: str, name: str, email: str, address: str) -> bool:
    """Registrar cliente con ID proporcionado."""
    if cid in DB["customers"]:
        return False
    DB["customers"][cid] = {
        "id": cid,
        "name": name,
        "email": email,
        "address": address,
        "history": [],      # lista de order ids
        "total_spent": 0.0,
        "category": "nuevo",  # nuevo, regular, VIP
    }
    DB["carts"][cid] = {"items": {}, "coupon": None}
    save_db(DB)
    return True

# se leen los datos del cliente 
def read_customer(cid: str) -> Optional[Dict]:
    return DB["customers"].get(cid)

#en caso que se quierasn actualizar los datos del cliente a travez de la variable update_customer
def update_customer(cid: str, **fields) -> bool:
    c = DB["customers"].get(cid)
    if not c:
        return False
    c.update(fields)
    save_db(DB)
    return True

 #  atraves de la variable categorize_customer para asignar la categoria segun el total del compra acomulada del cliente 
def categorize_customer(cid: str) -> None:
    """Asignar categoría según total de compras acumuladas."""
    c = DB["customers"].get(cid)
    if not c:
        return
    total = c.get("total_spent", 0.0)
    if total >= 5000:
        cat = "VIP"
    elif total >= 500:
        cat = "regular"
    else:
        cat = "nuevo"
    c["category"] = cat
    save_db(DB)

#atraves dela variable customer_discount_percent para customizar el porcentaje del descuento del cliente  
  
def customer_discount_percent(cid: str) -> float:
    """Porcentaje de descuento según categoría (ejemplo)."""
    c = DB["customers"].get(cid)
    if not c:
        return 0.0
    if c["category"] == "VIP":
        return 0.10
    if c["category"] == "regular":
        return 0.03
    return 0.0


# Carrito 
# se crea una variable add_to_cart para añadir al carrito 
# teniendo en cuenta los condicionales si el cliente, producto, cantidad, invalidad stock insuficiente si esto no se cumple se agregara al carrito 
def add_to_cart(cid: str, sku: str, qty: int = 1) -> Tuple[bool, str]:
    """Agregar producto al carrito validando stock."""
    if cid not in DB["customers"]:
        return False, "Cliente no existe"
    prod = DB["products"].get(sku)
    if not prod:
        return False, "Producto no existe"
    if qty <= 0:
        return False, "Cantidad inválida"
    if prod["stock"] < qty:
        return False, "Stock insuficiente"
    cart = DB["carts"].setdefault(cid, {"items": {}, "coupon": None})
    cart["items"][sku] = cart["items"].get(sku, 0) + qty
    save_db(DB)
    return True, "Agregado al carrito"

# atraves de la variable update_cart_quantity si carrito no existe como cantidad invalidad el producto sera eliminado del carrito 
def update_cart_quantity(cid: str, sku: str, qty: int) -> Tuple[bool, str]:
    """Modificar cantidad en carrito; qty==0 elimina."""
    cart = DB["carts"].get(cid)
    if not cart:
        return False, "Carrito no existe"
    if qty < 0:
        return False, "Cantidad inválida"
    if qty == 0:
        cart["items"].pop(sku, None)
        save_db(DB)
        return True, "Eliminado del carrito"
    
    #atraves de la variable prod se dan dos condiciones si el producto no existe o la cantidad es insuficiente sera falso o de lo contrario la canmtidad actualizada se retornara verdadero 
    prod = DB["products"].get(sku)
    
    if not prod:
        return False, "Producto no existe"
    if prod["stock"] < qty:
        return False, "Stock insuficiente"
    cart["items"][sku] = qty
    save_db(DB)
    return True, "Cantidad actualizada"

# se le asigna la variable remove_from_cart atraves del nombre cart 
def remove_from_cart(cid: str, sku: str) -> bool:
    cart = DB["carts"].get(cid)
    if not cart:
        return False
    if sku in cart["items"]:
        cart["items"].pop(sku)
        save_db(DB)
        return True
    return False
# se le asigna la variale create_coupon para crear un cupon de descuento dependiendo el producto 

def create_coupon(code: str, percent: Optional[float] = None,
                  fixed: Optional[float] = None,
                  min_total: Optional[float] = None) -> bool:
    if code in DB["coupons"]:
        return False
    # se pide el usuario que ingrese datos respectivos al cupon descuento 

    DB["coupons"][code] = {
        "code": code,
        "percent": percent,
        "fixed": fixed,
        "min_total": min_total or 0.0,
    }
    save_db(DB)
    return True

# con los datos del cupon ya ingresados se le asigna la variable apply_coupon para aplicar el
# descuento teniendo en cuenta si el carrito o el cupon existe de lo contrario
#  si no se demuestran que la variables no existen el cupon sera aplicado 
def apply_coupon(cid: str, code: str) -> Tuple[bool, str]:
    cart = DB["carts"].get(cid)
    if not cart:
        return False, "Carrito no existe"
    cp = DB["coupons"].get(code)
    if not cp:
        return False, "Cupón no existe"
    cart["coupon"] = code
    save_db(DB)
    return True, "Cupón aplicado"

# atraves de la variable cart_totals para calcular descuento envio total de los productos total y descuento de los productos 

def cart_totals(cid: str) -> Dict:
    """Calcular subtotal, descuento, impuestos, envío y total."""
    cart = DB["carts"].get(cid)
    if not cart:
        return {"subtotal": 0.0, "discount": 0.0, "tax": 0.0,
                "shipping": 0.0, "total": 0.0}
    subtotal = 0.0
    for sku, qty in cart["items"].items():
        p = DB["products"].get(sku)
        if not p:
            continue
        subtotal += p["price"] * qty
    # descuento por categoría cliente
    cust = DB["customers"].get(cid)
    cat_percent = customer_discount_percent(cid) if cust else 0.0
    cat_discount = round(subtotal * cat_percent, 2)
    # cupón
    coupon_discount = 0.0
    if cart.get("coupon"):
        cp = DB["coupons"].get(cart["coupon"])
        if cp and subtotal >= cp.get("min_total", 0.0):
            if cp.get("percent"):
                coupon_discount = subtotal * cp["percent"] / 100.0
            if cp.get("fixed"):
                coupon_discount += cp["fixed"]
#se efectua la operacion para calcular el subtotal de el envio impuesto, envio,  total y subtotal para mostrar en pantalla 

    subtotal_after = max(0.0, subtotal - cat_discount - coupon_discount)
    tax = round(subtotal_after * TAX_RATE, 2)
    shipping = 0.0 if subtotal_after > 100 else (10.0 if subtotal_after > 0 else 0.0)
    total = round(subtotal_after + tax + shipping, 2)
    return {
        "subtotal": round(subtotal, 2),
        "discount": round(cat_discount + coupon_discount, 2),
        "tax": tax,
        "shipping": shipping,
        "total": total,
    }


# Pedidos 
#se genera y se pone el estado para validar el pedido desde el carrito 
ALLOWED_STATES = ("pendiente", "en proceso", "enviado", "entregado", "cancelado")

# atraves de la variable create_order se crea un orden para generar un pedido de acuerdo a las condiciones dadas 
def create_order(cid: str, payment_method: str, address: Optional[str] = None
                 ) -> Tuple[bool, str]:
    """Generar pedido desde carrito; validar stock y actualizar inventario."""
    cart = DB["carts"].get(cid)
    cust = DB["customers"].get(cid)
    if not cart or not cust:
        return False, "Cliente o carrito no existe"
    if not cart["items"]:
        return False, "Carrito vacío"
    # validar stock
    for sku, qty in cart["items"].items():
        p = DB["products"].get(sku)
        if not p or p["stock"] < qty:
            return False, f"Stock insuficiente para {sku}"
        # se piden datos para el orden del dato del producto por pantalla 

    totals = cart_totals(cid)
    oid = gen_id("ORD")
    order = {
        "id": oid,
        "customer_id": cid,
        "items": cart["items"].copy(),
        "payment_method": payment_method,
        "address": address or cust["address"],
        "subtotal": totals["subtotal"],
        "discount": totals["discount"],
        "tax": totals["tax"],
        "shipping": totals["shipping"],
        "total": totals["total"],
        "state": "pendiente",
        "created_at": now_iso(),
        "estimated_delivery": (datetime.now() + timedelta(days=5)).date().isoformat(),
    }
    # actualizar inventario y registrar ventas
    for sku, qty in cart["items"].items():
        p = DB["products"][sku]
        p["stock"] -= qty
        p["sold"] += qty
        DB["sales"].append({
            "order_id": oid,
            "sku": sku,
            "qty": qty,
            "price": p["price"],
            "timestamp": now_iso(),
        })
    DB["orders"][oid] = order
    cust["history"].append(oid)
    cust["total_spent"] += order["total"]
    categorize_customer(cid)
    DB["carts"][cid] = {"items": {}, "coupon": None}
    save_db(DB)
    return True, oid

#  se le da nombre de la variable update_order_state para actualizar el orden de los estados del prodcuto 

def update_order_state(oid: str, new_state: str) -> Tuple[bool, str]:
    order = DB["orders"].get(oid)
    if not order:
        return False, "Pedido no existe"
    if new_state not in ALLOWED_STATES:
        return False, "Estado inválido"
    if order["state"] in ("entregado", "cancelado"):
        return False, "Pedido finalizado; no se puede cambiar"
    order["state"] = new_state
    # si se cancela, restaurar stock (simplificado)
    if new_state == "cancelado":
        for sku, qty in order["items"].items():
            if sku in DB["products"]:
                DB["products"][sku]["stock"] += qty
                DB["products"][sku]["sold"] = max(0, DB["products"][sku]["sold"] - qty)
    save_db(DB)
    return True, "Estado actualizado"

# la variable estimate_delivery para dar un tiempo estimado del envio 
def estimate_delivery(oid: str) -> Optional[str]:
    o = DB["orders"].get(oid)
    if not o:
        return None
    return o.get("estimated_delivery")


# Reseñas y calificaciones
# con la variable add_review para registra reseñas sobre el producto 
def add_review(cid: str, sku: str, rating: int, text: str) -> Tuple[bool, str]:
    """Registrar reseña y actualizar calificación promedio."""
    if cid not in DB["customers"]:
        return False, "Cliente no existe"
    p = DB["products"].get(sku)
    if not p:
        return False, "Producto no existe"
    if not (1 <= rating <= 5):
        return False, "Rating inválido"
    rid = gen_id("REV")
    review = {
        "id": rid,
        "customer_id": cid,
        "sku": sku,
        "rating": int(rating),
        "text": text,
        "helpful": 0,
        "created_at": now_iso(),
    }
    DB["reviews"][rid] = review
    p["ratings"].append(int(rating))
    p["avg_rating"] = round(sum(p["ratings"]) / len(p["ratings"]), 2)
    save_db(DB)
    return True, rid

def vote_helpful(review_id: str) -> bool:
    r = DB["reviews"].get(review_id)
    if not r:
        return False
    r["helpful"] += 1
    save_db(DB)
    return True

# con la variable v el usuario puede conseguir la revisiones de los productos 
def get_reviews_for_product(sku: str, sort_by_helpful: bool = True) -> List[Dict]:
    reviews = [r for r in DB["reviews"].values() if r["sku"] == sku]
    if sort_by_helpful:
        reviews.sort(key=lambda x: x["helpful"], reverse=True)
    else:
        reviews.sort(key=lambda x: x["created_at"], reverse=True)
    return reviews

# se muestran en patalla los reportes y recomendaciones de los productos 
# ---------- Reportes y recomendaciones ----------
def top_products_sold(top_n: int = 10) -> List[Tuple[str, int]]:
    counter = Counter({sku: p["sold"] for sku, p in DB["products"].items()})
    return counter.most_common(top_n)


def revenue_by_category() -> Dict[str, float]:
    rev = defaultdict(float)
    for s in DB["sales"]:
        sku = s["sku"]
        p = DB["products"].get(sku)
        if not p:
            continue
        rev[p["category"]] += s["price"] * s["qty"]
    return dict(rev)

# se muestran por pantalla el top de clientes 
def top_customers(top_n: int = 5) -> List[Tuple[str, float]]:
    counter = Counter({cid: c["total_spent"] for cid, c in DB["customers"].items()})
    return counter.most_common(top_n)

# se arroja una alerta en caso que no allan lo suficente productos asignados 
def low_stock_alert(threshold: int = 5) -> List[Dict]:
    return [p for p in DB["products"].values() if p["stock"] <= threshold]


def build_copurchase_matrix() -> Dict[Tuple[str, str], int]:
    co = Counter()
    for o in DB["orders"].values():
        items = list(o["items"].keys())
        for i in range(len(items)):
            for j in range(i + 1, len(items)):
                a, b = items[i], items[j]
                pair = tuple(sorted((a, b)))
                co[pair] += 1
    return dict(co)

# se dan recomendaciones para la cantidad de productos que hay 
def recommendations_for_sku(sku: str, top_n: int = 5) -> List[Tuple[str, int]]:
    co = build_copurchase_matrix()
    related = {}
    for (a, b), cnt in co.items():
        if a == sku:
            related[b] = cnt
        elif b == sku:
            related[a] = cnt
    items = sorted(related.items(), key=lambda x: x[1], reverse=True)
    return items[:top_n]

# se muestra en panatlla el top 5 o menos 
def trending_products(top_n: int = 5) -> List[Tuple[str, int]]:
    now = datetime.now()
    recent = Counter()
    older = Counter()
    for s in DB["sales"]:
        ts = datetime.fromisoformat(s["timestamp"])
        sku = s["sku"]
        if (now - ts).days <= 7:
            recent[sku] += s["qty"]
        else:
            older[sku] += s["qty"]
    growth = []
    for sku in set(list(recent.keys()) + list(older.keys())):
        r = recent.get(sku, 0)
        o = older.get(sku, 0)
        growth.append((sku, r - o))
    growth.sort(key=lambda x: x[1], reverse=True)
    return growth[:top_n]


#CLI mínimo

# se muestra en pantalla la interfas para la interaccion directa para el usuario 
def print_menu() -> None:
    print("\n--- E-commerce CLI ---")
    print("1) Crear producto")
    print("2) Buscar productos")
    print("3) Crear cliente")
    print("4) Agregar al carrito")
    print("5) Ver carrito y totales")
    print("6) Crear pedido desde carrito")
    print("7) Agregar reseña")
    print("8) Reportes")
    print("0) Salir")

# se asiganan bucles 
def run_cli() -> None:
    while True:
        print_menu()
        opt = input("Opción: ").strip()
        if opt == "0":
            break
        if opt == "1":
            sku = input("SKU: ").strip()
            name = input("Nombre: ").strip()
            cat = input("Categoría: ").strip()
            price = float(input("Precio: ").strip())
            stock = int(input("Stock: ").strip())
            desc = input("Descripción: ").strip()
            ok = create_product(sku, name, cat, price, stock, desc)
            print("Creado." if ok else "SKU ya existe.")
        elif opt == "2":

            # busqueda de producto 
            
            name = input("Buscar por nombre (enter para omitir): ").strip()
            cat = input("Categoría (enter para omitir): ").strip()
            pmin = input("Precio mínimo (enter para omitir): ").strip()
            pmax = input("Precio máximo (enter para omitir): ").strip()
            res = search_products(
                name or None,
                cat or None,
                float(pmin) if pmin else None,
                float(pmax) if pmax else None,
            )
            for p in res:
                print(p)
                
        # creacion y asignacion de la cuenta del cliente         
        elif opt == "3":
            cid = input("ID cliente: ").strip()
            name = input("Nombre: ").strip()
            email = input("Email: ").strip()
            addr = input("Dirección: ").strip()
            ok = create_customer(cid, name, email, addr)
            print("Cliente creado." if ok else "ID ya existe.")
            # se pide la cantidad de productos 

        elif opt == "4":
            cid = input("ID cliente: ").strip()
            sku = input("SKU: ").strip()
            qty = int(input("Cantidad: ").strip())
            ok, msg = add_to_cart(cid, sku, qty)
            print(msg)
        elif opt == "5":
            # se muestra por pantalla el carrito y el total 

            cid = input("ID cliente: ").strip()
            cart = DB["carts"].get(cid)
            print("Carrito:", cart)
            print("Totales:", cart_totals(cid))
        elif opt == "6":
            # se le pide al cliente deacuerdo a su id y metodo de pago 

            cid = input("ID cliente: ").strip()
            pm = input("Método de pago: ").strip()
            ok, msg = create_order(cid, pm)
            print("Pedido creado ID: " + msg if ok else "Error: " + msg)
        elif opt == "7":
            # el cliente puede dejar su reseña 

            cid = input("ID cliente: ").strip()
            sku = input("SKU: ").strip()
            rating = int(input("Rating (1-5): ").strip())
            text = input("Reseña: ").strip()
            ok, msg = add_review(cid, sku, rating, text)
            print("Reseña creada ID: " + msg if ok else "Error: " + msg)
        elif opt == "8":
            # muestra el top de cosas segun las recomendaciones y tendecias de los productos
            print("Top productos vendidos:", top_products_sold())
            print("Ingresos por categoría:", revenue_by_category())
            print("Top clientes:", top_customers())
            print("Productos bajo stock:", low_stock_alert())
            sku = input("Recomendaciones para SKU (enter omitir): ").strip()
            if sku:
                print("Recomendaciones:", recommendations_for_sku(sku))
            print("Tendencias:", trending_products())
        else:
            print("Opción Invalida.")


if __name__ == "__main__":
    print("Iniciando sistema de comercio electrónico(E-comerce) (datos:", DATA_FILE, ")")
    run_cli()
