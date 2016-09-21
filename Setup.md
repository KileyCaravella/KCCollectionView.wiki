KCCollectionView

An easier way to work with Collection Views
KCCollectionView does all of the hard work for you! It sets up the collection view and configures the cell for the user based on the specifications the user gives it (There are defaults if the user does not wish to enter all the information).

What is required to add to your project:
	
•	set the view controller as the delegate and data source of the collection view (if wish to use those features)
	
•	add `cellForItemAtIndexPath` and `numberOfItemsInSection` in the view controller (if it is the data source), and have the cell equal the `collectionViewName.cellForItemAtIndexPath` or `collectionViewName.numberOfItemsInSection` respectively. This way you can add subviews to the cell but the main layout is already done for you.

•	If you created the KCCollectionView programmatically, after you change the variables to be what you want, run `collectionViewName.resetLayout()` so it updates properly

Features
 - `numberCellsPerRow`: Int
 - `numberCellsInView`: Int
 - `equalCellsInRowsAndColumns`: Bool (used instead of `numberCellsPerRow` if this is desired) 
 - `cellCornerRadius`: CGFloat
 - `cellBorderWidth`: CGFloat
 - `cellBorderColor`: CGColor
 - `minimumColumnSpacing`: CGFloat (spacing between columns of cells)
 - `minimumRowSpacing`: CGFloat (spacing between rows of cells)
