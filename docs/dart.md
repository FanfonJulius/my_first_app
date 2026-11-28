# Lab 2: Dart exercises

## Step 1: price function
Link: https://dartpad.dev/?id=f5ef58d74a726f8bdc66cdc6a3b63153

Explanation: price uses named parameters. required forces the caller to give unit and quantity; discount has a default of 0, so I can leave it out.

## Step 2: findTown with ??
Link: https://dartpad.dev/?id=9942c539fc4d803e3d2fe868ed795606

Explanation: findTown returns String?, so it can be null. The ?? operator gives 'unknown' when the result is null, so the program cannot crash.

## Step 3: where, map, fold
Link: https://dartpad.dev/?id=c92c621333a4c0f9e16f319dde7d0fe6

Explanation: where keeps prices above 500, map adds 10 percent, fold adds all prices into one total.

## Step 4: Product class and async
Link: https://dartpad.dev/?id=715f949448a96efa467db5b1b5619838

Explanation: Product has a const constructor, a getter (isFree) and a method (describe). The async function waits 1 second with await without freezing the app.

## Inspector evidence (step 8)
- Widget selected: CircleAvatar in ProfileCard
- Size: [write your numbers]
- Constraints: [write your numbers]
- Main axis of the Row: horizontal
- Screenshot: docs/inspector.png

# Inspector evidence

- Widget selected: CircleAvatar in ProfileCard
- Size: 32*32
- Constraints: 64*64
- Main axis of the Row: horizontal