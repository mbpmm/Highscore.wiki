## Examples
Inside the source code you will find a project that has examples, if you have any questions or suggestions go to the [Issues](https://github.com/mbpmm/Highscore/issues) tab and i will try to help you!

## Structs:

- ### Scores

```
struct Scores
{
	int score; // Points or Score value.
	std::string nombre; // Name 
};
```

- ### Highscores

```
struct Highscores
{
	Scores highscores[TOP];// The top value is set to 10,  you can modify this value by changing the TOP number and recompiling the library file 
};
```

# Functions:

- ### InitiateScores
```
void InitiateScores(Highscores& scores);
```

This function is used to initiate the highscore list. By default the values added are: 
    - 0 for the score.
    - ABC for the name.

Use this code to see how it works!
```
void main()
{
	Highscores highscoreExample;
	InitiateScores(highscoreExample);

        for (int i = 0; i < TOP; i++)
	{
		cout << scores.highscores[i].nombre.c_str() << " - " << scores.highscores[i].score << endl;
	}
	
	cin.get();
}
```

- ### AddScore
```
void AddScore(Highscores& score, int points, std::string name, int position);
```

This function is used to add a score to the list. You must set the points, name and the position if you want to manually add the score.

Use this code to see how it works!
```
void main()
{
	Highscores highscoreExample;
	int pos = 4;
	string name = "Pancracio";
	int points = 230;

	InitiateScores(highscoreExample);
	AddScore(highscoreExample, points, name, pos);
	AddScore(highscoreExample, 340, "Ruben", 0);
	// AddScore(highscoreExample, 12, "Zoe", 4); // WARNING!!!! if the position is a value that you already use you 
        will delete the previous value stored.
        for (int i = 0; i < TOP; i++)
	{
		cout << scores.highscores[i].nombre.c_str() << " - " << scores.highscores[i].score << endl;
	}
	
	cin.get();
}
```

- ### Sort
```
void Sort(Highscores& scores);
```

This function is used to rearrange the highscore list from highest to lowest.

Use this code to see how it works!
```
void main()
{
	Highscores highscoreExample;
	int pos = 4;
	string name = "Pancracio";
	int points = 230;

	InitiateScores(highscoreExample);
	AddScore(highscoreExample, points, name, pos);
	AddScore(highscoreExample, 340, "Ruben", 0);
	// AddScore(highscoreExample, 12, "Zoe", 4); // WARNING!!!! if the position is a value that you already use you 
        will delete the previous value stored.
	Sort(highscoreExample); //Arranges the values added from from highest to lowest

        for (int i = 0; i < TOP; i++)
	{
		cout << scores.highscores[i].nombre.c_str() << " - " << scores.highscores[i].score << endl;
	}
	
	cin.get();
}
```