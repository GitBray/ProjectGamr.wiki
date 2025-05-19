Filter Buttons on the Explore screen are made to filter out either playstyle or type of game you are looking for people for on the People screen.

Selected buttons are preserved using a FilterViewModel, and used to filter profiles in the swipe feed(PeopleFragment).
  Pressing a button toggles a value in a Set<String> like "Casual" or "FPS".
  Button remains pressed when returned to Explore screen.
  PeopleFragment retrieves selected values and filters it.

private val _selectedPlaystyles = MutableStateFlow<Set<String>>(emptySet())
val selectedPlaystyles: StateFlow<Set<String>> get() = _selectedPlaystyles

fun togglePlaystyle(style: String) {
    val updated = _selectedPlaystyles.value.toMutableSet()
    if (!updated.add(style)) updated.remove(style) // Toggle logic
    _selectedPlaystyles.value = updated
}


Selected buttons are preserved using a shared ViewModel, so the UI state stays across the different screens(fragments). 
  Pressing a button causes the button to light up, visually indicating it is pressed.
  Button remains light up until the user presses it again, turning it off. 
  As long as the button is light up, the filtering stays active.

casualButton.setOnClickListener {
    filterViewModel.togglePlaystyle("Casual")
}
filterViewModel.selectedPlaystyles.observe(viewLifecycleOwner) { playstyles ->
    casualButton.isChecked = "Casual" in playstyles
}

