The `comproso/framework` includes four Eloquent Models. In addition, it expects a valid User Eloquent Model which is per default `App\User`.

## Test Model
The default Test Model is `Comproso\Framework\Models\Test`. A test can be a test template (of type test) or a testing project (of type project) that is a specific data collection.

## Page Model
The default Page Model is `Comproso\Framework\Models\Page`. A page test page contains (abstract) test items.

## Item Model
The default Page Model is `Comproso\Framework\Models\Item`. An (abstract) item links to a specific item defined within the Item model.

## Result Model
The default Page Model is `Comproso\Framework\Models\Result`. Stores testing results.