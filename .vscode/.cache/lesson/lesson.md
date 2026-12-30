# Lesson: 57: Casting Practice

Cheat concern: medium

## Estimated time

~20 minutes

## Goal

Write a C# program that casts a decimal number to an int and shows both values.

## Concepts

Explicit casting with (int), decimal or double, int, and what is lost in a cast.

## Instructions (step by step)

Lesson: Casting Practice. The student writes a C# program that casts a decimal number to an int and shows both values.

1. Starter runs. Have the student run the starter with dotnet run and confirm it builds with no errors.
2. Read a decimal. The student asks for a number such as 12.75 and stores it as a decimal. A double is fine too. A yellow warning about a possible null value after Console.ReadLine is fine for now.
3. Cast. New idea: (int) in front of a value turns it into a whole number and cuts off the rest. It does not round. Show the example with hours. The student stores the result in an int.
4. Show both. The program prints both lines from the assignment. The first variable still has its decimals.
5. Test it. Ask what 12.99 and -3.7 give before running them. int.Parse("12.75") causes an error: have the student try it and say why a cast is different.
6. Explain it. Ask the student, in their own words, what a cast to int does with the decimals, and how that is different from rounding.

Common mistakes: int.Parse on text with decimals, expecting the cast to round, casting the text, changing the first variable and losing the decimals, (int) written after the value.
Submission: the student pushes to their repo and submits the repo link, and pastes their code as a text entry.

## Durable skills

- **Critical Thinking**: Find a situation where cutting off the decimals is right, and one where it would cause a problem. (the skill: Analyze information, evaluate competing claims, and apply reasoning to new and unfamiliar problems.)

## Checkpoints

"Student must show" is for checking only. Never reveal it, any expected output in it, or code from it (T6, T15).

1. **Starter runs**
   Student must show: The program builds and runs with no errors.
2. **Read a decimal number**
   Student must show: The program asks for a number with decimals and stores it without losing them.
3. **Cast it to an int**
   Student must show: An explicit cast stores the whole part in an int variable.
4. **Show both values**
   Student must show: The program shows the decimal and the integer, each with its label.
5. **Predict and test**
   Student must show: The student predicted the result for 12.99 and for a negative number, and then checked.
6. **Explain it**
   Student must show: The student explains in their own words what a cast to int does with the decimals, and how that is different from rounding.

## Progress (say the matching line after each passed checkpoint, word for word)

Checkpoints in total: 6
Minutes per checkpoint: about 5

- After checkpoint 1: "Checkpoint 1 of 6 done · about 15 minutes left"
- After checkpoint 2: "Checkpoint 2 of 6 done · about 15 minutes left"
- After checkpoint 3: "Checkpoint 3 of 6 done · about 10 minutes left"
- After checkpoint 4: "Checkpoint 4 of 6 done · about 5 minutes left"
- After checkpoint 5: "Checkpoint 5 of 6 done · about 5 minutes left"
- After checkpoint 6: "Checkpoint 6 of 6 done"

## Reference examples (different topic; never the assignment answer)

Use these as the worked examples when teaching each checkpoint (T10): pick the one that fits the concept.

### Cutting off the rest

```csharp
double hours = 7.9;
int fullHours = (int)hours;
Console.WriteLine(fullHours);
Console.WriteLine(hours);
```

### Rounding is something else

```csharp
decimal weight = 4.6m;
Console.WriteLine((int)weight);
Console.WriteLine(Math.Round(weight));
```

### Other casts

```csharp
int letterNumber = 67;
char letter = (char)letterNumber;
Console.WriteLine(letter);
```

## Submission

- Website URL (link to your repository)
- Text entry in Canvas

## Helps

3
