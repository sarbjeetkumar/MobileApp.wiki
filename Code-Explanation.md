### How i get a image at random place 

`  

public void createGhost()
        {
            ghostcount();

             int randomNumber =  ran.Next(0 , 5);

            int randomX = ran.Next(1 , 6);
            int randomY = ran.Next(1, 6);       
            switch (randomNumber)
            {
                
                //if number 1 select Green Ghost Class 
                case 1:
                    if (randomNumber == 1)
                    {

                        gGhost.getImage().SetValue(Grid.RowProperty,randomX);
                        gGhost.getImage().SetValue(Grid.ColumnProperty,randomY);
                        gameGrid.Children.Add(gGhost.getImage());
                        gGhost = new GreenGhost();`


First I generate the random number .

Secondly i made columns in grid in the grid and place the image at random place . calling the method(gGhost.getImage()).
