# Shops Collection

Every document of firestore collection or sub-collection contains a unique `id` filed

### Schema

```ts
interface Shop {
  name: string;
  description: string;
  owner: ShopOwner; // This is a Firebase Map field
  mainLocation: Required<Location>; // This is a Firebase Map field
  locations: Location[]; // Every shop contains sub-collection of locations
  products: Product[]; // Every shop contains sub-collection of available products
}

interface ShopOwner {
  id: string;
  firstName: string;
  lastName: string;
  avatarUrl: string;
}
```

### Validation

* **name** - shop name
* **description** - how to reach the shop, additional tips on how to find shop
* **owner** - base information about shop owner
* **mainLocation** - shop main location
* **locations** - sub-collection of all other locations (we can think about limiting it to `n` max locations)

## Locations Sub-Collection

`Locations` is sub-collection of `Shops` collection.

### Schema

```typescript
interface Location {
  geoPoint: GeoPoint; //Firebase GeoPoint
  description?: string;
  photoUrl?: string;
}
```

### Validation

* **geoPoint** - shop geo latitude and longitude
* **description** - how to reach the shop, additional tips on how to find shop
* **photoUrl** - optional url to photo of the shop under given location from Firebase Storage Bucket

## Products Sub-Collection

`Products` is sub-collection of `Shops` collection.

### Schema

```ts
interface Product  {
  name: string;
  photoUrl: string;
  categories: string[]; // This is Firebase Array field
  quantityUnit: string;
  description?: string;
}
```

### Validation

* **name** - product name
* **description** - product description
* **photoUrl** - url to product picture from Firebase Storage Bucket
* **categories** - all categories products can fit in
* **quantityUnit** - unit of product needed to calculate total price for the offer, for example `kg` → `kg/PLN`

# Offers Collection

### Schema

```typescript
interface Offer {
  unitPrice: number;
  baseProductInfo: ProductSubCollection; // This is Firebase Map field
  baseShopInfo: BaseShopInfo; // This is Firebase Map field
  productsInOffer: number;
  description?: string;
}

interface BaseProductInfo {
  id: DocumentReference; // reference to single product document from shops/{shop_id}/products sub-collection
  photoUrl: string;
  quantityUnit: string;
  categories: ProductCategory[];
}

interface BaseShopInfo {
  shopId: DocumentReference; // reference to single shop document from shops collection
  shopOwnerId: string;
  locationId: string;
  name: string;
  geoPoint: GeoPoint;
}

enum ProductCategory {
  FRUITS = 0,
  VEGETABLES = 1,
  JUICES = 2,
  JAM = 3,
  NUTS = 4,
  HERBS = 5,
  OTHER = 6,
}
```

### Validation

* **shopID** - id of the shop that's the offer is assigned to
* **shopID** - id of the shop owner who created this offer
* **productID** - id of the product associated with offer
* **unitPrice** - price of single product in offer
* **productsInOffer** - total number of products in offer
* **description** - optional offer description


# Users Collection

### Schema

```typescript
interface User {
  firstName: string;
  lastName: string;
  avatarUrl: string;
  email: string;
  password: string;
  type: UserType;
}

enum UserType {
  USER = 0,
  VENDOR = 1
}
```

### Validation

* **firstName** → user first name
* **lastName** → user last name
* **avatarUrl** - url to user picture from Firebase Storage Bucket
* **email** → user email address
* **password** → hashed password
* **userType** → user privileges farmer or regular user
