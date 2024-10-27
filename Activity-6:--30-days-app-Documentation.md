https://dev.to/nickitax/scrolling-scrolling-recyclerview-for-android-with-kotlin-561n

---

# Theme Planning

- Coding - Programming theme
    
    > 30 days of Coding with documentaries each day.
    > 

# Text and Images

<aside>
📢

Gather or create the text and images you will use in your app.

</aside>

# Implementation

We need:

- Recycler View - For scrolling list which displays the 30 cards.
    
    > makes it easy to efficiently display large sets of data.
    > 
- Model -  This will represent the data that you want to display in the Recycler View.
    
    > a set of classes that hold your data and business logic.
    > 
- Adapter - This will be responsible for binding the data to the Recycler View.
    
    > Adapters act **like a bridge** between UI components and data sources. Here data source is the source from where we get the data and UI components are list or grid items in which we want to display that data.
    > 
- Layout - Defines the structure of each tip item in the Recycler View.

# App Bar Title

- Let’s make the title first, we use tool bar:
    
    ```kotlin
    <?xml version="1.0" encoding="utf-8"?>
    <androidx.coordinatorlayout.widget.CoordinatorLayout
        xmlns:android="http://schemas.android.com/apk/res/android"
        xmlns:tools="http://schemas.android.com/tools"
        xmlns:app="http://schemas.android.com/apk/res-auto"
        android:layout_width="match_parent"
        android:layout_height="match_parent">
    
        <com.google.android.material.appbar.AppBarLayout
            android:layout_width="match_parent"
            android:layout_height="wrap_content">
    
            <androidx.appcompat.widget.Toolbar
                android:id="@+id/toolbar"
                android:layout_width="match_parent"
                android:layout_height="?attr/actionBarSize"
                app:title="30 days Code App"
                app:layout_scrollFlags="scroll|enterAlways"/>
    
        </com.google.android.material.appbar.AppBarLayout>
    
        <androidx.recyclerview.widget.RecyclerView
            android:id="@+id/recyclerView"
            android:layout_width="match_parent"
            android:layout_height="match_parent"
            app:layout_behavior="@string/appbar_scrolling_view_behavior"/>
    
    </androidx.coordinatorlayout.widget.CoordinatorLayout>
    ```
    
![image](https://github.com/user-attachments/assets/a00578f1-b167-4e6d-b998-af64b2052fb9)


# Model Class

The `Recycler View` will remain unchanged. Now we'll define our `Model Class`, which will structure the content displayed in the Recycler View and serve as our UI.

> The model class is responsible for two key things:
> 
> 1. **Data Structure**: It defines the data that will be displayed in the Recycler View.
> 2. **UI Structure**: It defines the visual elements that will be used to represent each item in the Recycler View.

### Create “model” package

![image](https://github.com/user-attachments/assets/1de4f1a1-6fe8-4fcc-815b-b4dfb101e7d2)


# **Day data class**

```kotlin
package com.example.a30daysapp.model

data class Day(
    val dayNumber: Int,
    val dayTitle: String,
    val dayImageResId: String,
    val dayDescription: String

)
```

- Day class represents the structure of the data we will be displaying in our Recycler View. Each instance of Day will represent one item in our list of 30 days.

<aside>
❓

but why `data class` ? 

- because it’s a `class`, which is essentially a blueprint for the properties of `day`.

we use this because It reduces boilerplate code and keeps your data organized in a reusable structure.

</aside>

# Adapter

- **DayAdapter as the Bridge to the UI**

```kotlin

class DayAdapter(private val days: List<Day>) : RecyclerView.Adapter<DayAdapter.DayViewHolder>()

```

- `DayAdapter` extends `RecyclerView.Adapter`, which means it’s designed to handle displaying a list of items in a `RecyclerView`.
- **Purpose**: Take each `Day` object, extract its data, and display it in a list. `DayAdapter` acts as the bridge between your raw data (the list of `Day` objects) and the `RecyclerView`.

### **ViewHolder for Managing Views**

```kotlin

class DayViewHolder(itemView: View) : RecyclerView.ViewHolder(itemView) {
    val dayNumberTextView: TextView = itemView.findViewById(R.id.dayNumberTextView)
    val dayTitleTextView: TextView = itemView.findViewById(R.id.dayTitleTextView)
    val dayDescriptionTextView: TextView = itemView.findViewById(R.id.dayDescriptionTextView)
    val dayImageView: ImageView = itemView.findViewById(R.id.dayImageView)
}

```

- `DayViewHolder` holds references to the individual views (`TextView`, `ImageView`, etc.) within a single item layout.
- **Purpose**: Bind each `Day` object’s data to these views so they display correctly in the `RecyclerView`.

### **Inflate Item Layout in `onCreateViewHolder`**

```kotlin

override fun onCreateViewHolder(parent: ViewGroup, viewType: Int): DayViewHolder {
    val view = LayoutInflater.from(parent.context)
        .inflate(R.layout.item_day, parent, false)
    return DayViewHolder(view)
}

```

- **`inflate`** creates (or “inflates”) an instance of `item_day` XML layout, which defines how each item in the list should look.
- This layout is passed to the `DayViewHolder`, so each view holder has access to the views inside it.
- **Purpose**: Create and initialize the layout for each item in the list.

### **Binding Data in `onBindViewHolder`**

```kotlin

override fun onBindViewHolder(holder: DayViewHolder, position: Int) {
    val day = days[position]  // Get the current day item
    holder.dayNumberTextView.text = "Day ${day.dayNumber}"
    holder.dayTitleTextView.text = day.dayTitle
    holder.dayDescriptionTextView.text = day.dayDescription

    // Set image resource
    val resourceId = holder.dayImageView.context.resources.getIdentifier(
        day.dayImageResId, "drawable", holder.dayImageView.context.packageName
    )
    if (resourceId != 0) {
        holder.dayImageView.setImageDrawable(
            AppCompatResources.getDrawable(holder.dayImageView.context, resourceId)
        )
    }
}

```

- **`onBindViewHolder`** is called each time a new item is about to be displayed in the list.
- It **binds** data from a specific `Day` object (at the given `position`) to the views in `holder`.
- **Purpose**: Take each `Day` item and display it in the correct views.

### **Returning Item Count**

```kotlin

override fun getItemCount() = days.size

```

- `getItemCount` tells the `RecyclerView` how many items to display, based on the size of `days`.
- **Purpose**: Define the total number of items to show in the list.

---

### Code Flow:

1. **Data**: `Day` data class represents a single day’s data structure.
2. **Adapter**: `DayAdapter` is created to link the data with the UI.
3. **ViewHolder**: `DayViewHolder` binds data to the views.
4. **onCreateViewHolder**: Creates and inflates each item’s layout.
5. **onBindViewHolder**: Binds each `Day` item’s data to the views.
6. **getItemCount**: Returns the total count of items in the list.

Using this setup, you’re turning the data in each `Day` instance into visible, interactive items within a `RecyclerView`

# Writing the Content

currently, our code sucks. as we can only display 30 view card clones. we want them as independently displayed from day 1 - 30 with each different contents. we have options:

- hard code it
- store it in JSON data
- or store it in a database

---

# Decision Making

- JSON - using this more seems more flexible and simple, and used for large scale projects. but there’s a performance cost.
- Hard coding - its also simple, and can be flexible and it’s way more performance wise.

<aside>
💡

Decision: Use Hard coding
- Because What we are making here is just a static project, and we want our project performance to be optimum.

</aside>

# Hard Coding

- remember to upload the images that are to be displayed and used in the `data class` .

**In the MainActivity.kt:**

```kotlin
     // Create a static list of days
        val days = listOf(
            Day(1, "Discord Friends", R.drawable.dc.toString(),"A`brain rot before locking in` mechanic of mine is checking out my discord.",
            ),
            Day(2, "Blue screen of Death",    R.drawable.bluescreen_of_death.toString(),"I was playing and suddenly, blue screen of death greeted me. perhaps a sign to get back on the grind?",
            ),
            Day(3, "Blender Things", R.drawable.doing_blender.toString(), "I am making a game on the side so i thought it's good to also learn blender. very fun!"
            ),
            Day(4, "Arduino Class", R.drawable.doing_arduino.toString(), "I have a classmate who is very good at this subject! she knows her thang! sheesh, i should work hard and catch up!"
            ),
            Day(5, "Boring Class", R.drawable.class_day_w_friend.toString(), "I had a boring class and in the end, we didn't do anything. . . maybe being unproductive is sometimes good?"
            ),
            Day(6, "CSS Battle!", R.drawable.css_battle_w_classmates.toString(), "Our Instructor made us battle with css, whoever copies the reference accurately and as fast as possible wins, no cheating. but someone did so we all got 0, true story."
            ),
            Day(7, "Coding in Another World", R.drawable.coding_on_diff_dorm.toString(), "I had a power outbreak in my place while i had some activity to pass, so i asked a friend if he could let me in his dorm for 5 hours. in the end, we played together which resulted my submission late.  I had no regrets."
            ),
            Day(8, "Javascript", R.drawable.fcc_js.toString(), "Javascript sucks for finding errors, perhaps i'll try typescript next time? lol."
            ),
            Day(9, "Being Responsive", R.drawable.responsive_web_design.toString(), "Making a responsive web design in pure css makes my head hurt! if i fix that, i ruin the other. if i fix it again, i break the whole thing. this is too time consuming, i suggest adding libraries huhuhu."
            ),
            Day(10, "Certified Beginner", R.drawable.fcc_certificate.toString(), "It does not do much, but i have to admit that receiving this kind of certificate made my efforts worth it. I feel acknowledged."
            ),
            Day(11, "Best way to Learn is to Teach", R.drawable.content_programmer.toString(), "I decided to document how i code while i am explaining with english, for 1 month, I learned that I love sharing things that I learned to others."
            ),
            Day(12, "Errors are Lurking", R.drawable.fixing_git_error.toString(), "I tried to git clone a repo project that i made from home to a different PC, and i found a new error that i had not seen before. in the end, i solved it."
            ),
            Day(13, "I love Flutter!", R.drawable.flutter_project.toString(), "I wanted to learn App development, and so i did learn. I'm currently building this project with kotlin, but my first love was flutter. but we're no longer together."
            ),
            Day(14, "Trash Projects Game Development Edition", R.drawable.godot_projects.toString(), "Web development, App development, Now . . . I want Game Development. These are all thrash, but hey. I am learning from these as a stepping stone. and as long as i progress, i am fine with my projects being trash."
            ),
            Day(15, "Random Shot", R.drawable.godot_ins_panel.toString(), "I'm doing the coding challenge, this is just a random shot to show the evidence of it."
            ),
            Day(16, "How?", R.drawable.godot_line_count.toString(), "It didn't work. why? now, it works. why? I am confuse..very confused ungga bungga."
            ),
            Day(17, "i-it's my first time...kyah~", R.drawable.godot_asset.toString(), "I usually make 3D games because I don't like 2D games much, but hey, there's no hurting when we expose ourselves to the unknown, right? we only gain."
            ),
            Day(18, "Don't do long git commit, makapa sal it.", R.drawable.happy_git_commit.toString(), "I used to do Long Git commits and according to the internet, from the professional developers; it is not conventional as it will confuse other devs when git tracking."
            ),
            Day(19, "Learning from the Very Best", R.drawable.learning_from_best.toString(), "I had a class and i realized, that when learning from professionals, especially from the best. It inspires me to be like them and continue my endeavors."
            ),
            Day(20, "Eat your Frogs!", R.drawable.outdue_todo_lists.toString(), "Eat your biggest frog, if we deny. then we deny ourselves. essentially losing our belief on our selves, that's why we stress about our tasks then we get depressed."
            ),
            Day(21, "Hoodie Jackets are the batman suits of IT-CS students", R.drawable.outfitcheck_black_library.toString(), "I believe the title of this Day 21 to be true, but mine just went in for laundry so i'm sort of on a disguise. outfit check!"
            ),
            Day(22, "My money goes to my stomach", R.drawable.pampering_myself.toString(), "I worked hard for my school activities, and for my side projects. so i bought myself some food as a reward. it feels good when you treat yourself when you did good for yourself and not the way around it."
            ),
            Day(23, "Errors used to be scary, not Anymore!", R.drawable.powershell_selenium.toString(), "For me, when coding and building a project or an activity and then i get an error, i no longer get scared or stressed. getting an error now feels like a house chore that our parents ordered us before we continue our development."
            ),
            Day(24, "I didn't know debuggers exist!", R.drawable.powershell_errors.toString(), "I wish i knew about debuggers and how they worked when i was making this side project of mine. This was an automation project, it consumed lots of my time! i did more debugging than writing code for development."
            ),
            Day(25, "We're just Googling Experts", R.drawable.using_this_solution_git_error.toString(), "remember the git error? I eventually found the solution for the error i had!"
            ),
            Day(26, "Making a Side Project: Quickie", R.drawable.side_project_quickie.toString(), "Whether I go to class or learn from home, I have to open up and log in again to certain sites for my needed tools which is quite a hassle especially when going to school! —so I made `Quickie`."
            ),
            Day(27, "I am Speed", R.drawable.speedrunning_web_project.toString(), "This is a Web Development project that we were tasked to make a User Profile with animations and designs, i was not able to finish it on time because i procrastinated, i got 0 out of 100. What a bitter Lesson it was."
            ),
            Day(28, "How to React?", R.drawable.words_of_appreciation.toString(), "I know most of these cards are from dudes like me, but even so. i did not know how to handle these appreciations. but i did know that i was happy."
            ),
            Day(29, "Before we code, we eat", R.drawable.eating_mid_programming_session.toString(), "we are programmers, but we are not robots. we're still human. so i ate. . . .yes, it's unhealthy."
            ),
            Day(30, "BMO code", R.drawable.bmo_code.toString(), "I'm making a FreecodeCamp Certification project and dubbed it as BMO calculator, it has animations. and i had fun!"
            ),
        )

        // Set up the adapter
        dayAdapter = DayAdapter(days)
        recyclerView.adapter = dayAdapter
```

# Designing

### The shape of the image:

- in the `drawables`, i created a new xml for the shapes of my images.
    
    ```python
    <!-- res/drawable/rounded_background.xml -->
    <shape xmlns:android="http://schemas.android.com/apk/res/android">
        <solid android:color="?attr/colorSurface" /> <!-- Material 3 surface color -->
        <corners android:radius="20dp" /> <!-- Rounded corners -->
    </shape>
    
    ```
    
- I then applied it on my `ImageView` on my `item_day.xml`:

```python
   <ImageView
        android:id="@+id/dayImageView"
        android:layout_width="match_parent"
        android:layout_height="200dp"
        android:scaleType="centerCrop"
        android:layout_marginTop="8dp"
        android:background="@drawable/shape"
        android:clipToOutline="true"
        />
```

### Theme

- I only changed the **primary color, background, and the font color, so first we have to update our `colors.xml`:**

```python
<resources>
    <color name="primaryColor">#6200EE</color>
    <color name="primaryVariant">#3700B3</color>
    <color name="secondaryColor">#FF9800</color>
    <color name="backgroundColor">#FFFFFF</color>
    <color name="textColor">#FFFFFF</color>
</resources>

```

- and then, these are to be applied on our `item_day.xml`

```python
<?xml version="1.0" encoding="utf-8"?>
<LinearLayout xmlns:android="http://schemas.android.com/apk/res/android"
    android:layout_width="match_parent"
    android:layout_height="wrap_content"
    android:orientation="vertical"
    android:padding="16dp">

    <TextView
        android:textColor="@color/secondaryColor"

        android:id="@+id/dayNumberTextView"
        android:layout_width="wrap_content"
        android:layout_height="wrap_content"
        android:textStyle="bold"
        android:textSize="18sp"/>

    <TextView
        android:textColor="@color/textColor"
        android:id="@+id/dayTitleTextView"
        android:layout_width="wrap_content"
        android:layout_height="wrap_content"
        android:textSize="16sp"/>

    <ImageView
        android:id="@+id/dayImageView"
        android:layout_width="match_parent"
        android:layout_height="200dp"
        android:scaleType="centerCrop"
        android:layout_marginTop="8dp"
        android:background="@drawable/shape"
        android:clipToOutline="true"
        />

    <TextView
        android:textColor="@color/textColor"
        android:id="@+id/dayDescriptionTextView"
        android:layout_width="wrap_content"
        android:layout_height="wrap_content"
        android:textSize="14sp"/>

</LinearLayout>
```