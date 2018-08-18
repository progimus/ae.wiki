# Documentacion MongoDB para un Monobo

## Cambiar de base de datos o crearla

```
use <database>
```

Ejemplo:

```sql
use ae
```

## Crea colleccion

```
db.createCollection(<collection>)
```

Ejemplo:

```javascript
db.createCollection('questions')
```

## Insertar documento

```
db.<collection>.insert(<documento>)
```

Ejemplo:

```javascript
db.questions.insert({
    question: 'Esto es el enunciado de la pregunta',
    answers: [
        {
            id: 'a',
            answer: 'Esto es la respuesta A'
        },
        {
            id: 'b',
            answer: 'Esto es la respuesta B'
        },
        {
            id: 'c',
            answer: 'Esto es la respuesta C'
        }
    ],
    correctAnswer: 'b',
    image: 'Cadena de texto en base64'
})
```

## Seleccionar documento

```
db.<collection>.find(<documento>)
```

Ejemplo:

* Seleccionar todas las preguntas

```javascript
db.questions.find({})
```

* Seleccionar una pregunta por question:

```javascript
db.questions.find({
    question: 'Esto es el enunciado de la pregunta'
})
```

* Seleccionar todas las preguntas con respuesta correcta a:

```javascript
db.questions.find({
    correctAnswer: 'a'
})
```

## Eliminar documento

```
db.<collection>.remove(<documento>)
```

Ejemplo:

* Eliminar todas las preguntas:

```javascript
db.questions.remove({})
```

* Eliminar pregunta por question:

```javascript
db.questions.remove({
    question: 'Esto es el enunciado de la pregunta'
})
```

* Eliminar todas las preguntas con respuesta correcta a:

```javascript
db.questions.remove({
    correctAnswer: 'a'
})
```

## Funciones interesantes

Estas funciones se pueden utilizar en 

### limit(): Limita el numero de resultados

**Ejemplo:** Mostrar los 10 primeros resultados

```javascript
db.questions.find({}).limit(10)
```

### skip(): Salta n resultados

**Ejemplo:** Saltar los primeros 10 resultados

```javascript
db.questions.find({}).skip(10)
```

**Nota:** Ademas se pueden concatenar

```javascript
db.questions.fint({}).limit(10).skip(10)
```

Muestra los resultados del 10 al 20.