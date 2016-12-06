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



###How i call Replace the image when ghost died .

`
//constructor 
        public GreenGhost()
        {
            taps = 1;
            
            gGhost.Tapped += GGhost_Tapped;
        }

        private void GGhost_Tapped(object sender, Windows.UI.Xaml.Input.TappedRoutedEventArgs e)
        {
            //throw new NotImplementedException();
            if (taps != 0)
            {
                //do something
                taps--;
                GamePage.score += 5;
            }
            if (taps == 0)
            {
                //create a diffrent image which shows ghost died 
                //call some method to change the image with death image
                getFinalKillImage();

            }
        }



        //create a method which return a image source to replace a image on the screen 
        public string getKillImage()
        {
            //absolutye path
            string imagePath = "ms-appx:///Data/ghostDied.png";
            return imagePath;


        }

        //Method to get a image path 
        public Image getFinalKillImage()
        {
            gGhost.Source = new BitmapImage(new Uri(getKillImage()));
            return gGhost;
        }

`

Then i call the constructor of the related class for example if green ghost is placed on the grid then call green ghost constructor by calling gGhost = new GreenGhost(), and  from current class constructor call  getFinalKillImage(); method which actually call another method and changes the current image to blood drop image .


###How i check score and update minimum and maximum ghosts .

`

 //init method check score and set min and max ghosts on the screen  
        public  void init()
        {
            //check score and do changes in game
            //check for how many user missed 
            //decide to continue or game over 

            if(score == 30)
            {
                minimumGhosts = 2;
                maximumGhosts = 4;
                
            }

            if(score == 50)
            {
                minimumGhosts = 3;
                maximumGhosts = 5;
            }


            else if (countGhosts > 30 && score < 50)
            {
                //do something  
                Timer.Stop();


                this.Frame.Navigate(typeof(ScorePage));


            }

            else if (countGhosts > 40 && score < 80)
            {
                //do something  
                Timer.Stop();


                this.Frame.Navigate(typeof(ScorePage));


            }


        }



`

This Method does some decision statements and decide what to do according to score and how many ghosts user missed .

