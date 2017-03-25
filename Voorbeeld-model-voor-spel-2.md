```
$result = array(
    new Game2Assignment(
        1, //id
        new AssignmentSettings( // settings
            3600,    //maxTime in seconds
            10,      //maxScore
            1,       //consecutionIndex
            true,    //isBonus
            "test 1" //description
        ),
        new AssignmentResult( // result
            8,      //resultScore
            1500    //resultTime
        ),
        new Game2Location( // location
            "Location A", // name
            new Position(
                4.577211, // longitude
                51.897791 // lattitude
            ),
            "", // description
            "", // image
            "", // code
        ),
        new Game2Question( //question
            "ImageName", // image
            "Question 1", // question
            "Answer 1", // answer
            array( // multipleChoiceAnswers
                "Answer 1",
                "Answer 2",
                "Answer 3"
            ),
            false, //  isOpenQuestion,
            true// isMultipleChoice
        )	
    ) // <- De tekst hierboven is 1 opdracht. Hier een comma zetten en dan kan je verder met new Game2Assignment.
);