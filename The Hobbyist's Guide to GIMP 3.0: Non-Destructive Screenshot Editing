# The Hobbyist's Guide to GIMP 3.0: Non-Destructive Screenshot Editing

This guide is for hobbyists who want to get a smooth, manageable workflow for editing screenshots on Linux using GIMP. With the new GIMP 3.0, many tasks are now non-destructive, but you can achieve that workflow for almost everything else with a few simple techniques.  
Make sure to download Gimp 3.0 or newer ([Flathub](https://flathub.org/en/apps/org.gimp.GIMP)) first.

## Why GIMP 3.0 is great for filters and effects

GIMP 3.0 has a fantastic new feature: non-destructive filters. This is perfect for when you want to experiment with lighting, colors, and effects.  
**The old way (before 3.0):** If you applied a filter, it was permanently "baked" into the image. To change it, you had to undo every step after it or start over from a backup.  
**The new way (GIMP 3.0 and newer):** Many filters now appear as a separate effect with an "fx" icon next to the layer.

* **Edit anytime:** You can double-click the "fx" icon to re-open the filter's settings and fine-tune them.  
* **Real-time previews:** See your changes instantly, without having to repeatedly apply and undo.  
* **Never lose your progress:** You can adjust a filter's settings even after saving and reopening your project (`.xcf` file).

## How to handle the rest (non-destructive retouching)

Even though some tools like healing and cloning are still "destructive," you can get around this by working with layers. This protects your original image data and gives you the flexibility to change your mind later.

### Workflow for non-destructive retouching:

1. **Open your image** in GIMP. Your screenshot will appear as the "background" layer.  
2. **Duplicate the layer:** Right-click your screenshot layer in the Layers panel and select "Duplicate Layer." This is your safety net.  
3. **Create a transparent layer for edits:** Go to the Layers menu and select **Layer \> New Layer**. In the dialog that appears, give it a name like "Retouch Layer" and fill it with **Transparency**.  
4. **Work on the transparent layer:**  
   * Select the **Healing Tool** or **Cloning Tool** from the toolbar.  
   * In the tool options, check the box that says "**Sample Merged**." This tells the tool to "look" at all visible layers for its source pixels, but it will only apply the changes to your transparent "Retouch Layer."  
5. **Start retouching:** Use the tool to remove any distracting elements. Since you're working on a separate layer, you can easily hide, delete, or adjust the opacity of your retouching at any time.

## Your fail-safe strategy: Backups

Creating regular backups is a great way to guarantee a smooth experience. Here's a simple, reliable process:

1. **Save your original:** Always make a copy of your initial screenshot and store it in a separate folder.  
2. **Save your work:** Regularly save your GIMP project file as a `.xcf` file. This format saves your layers and effects, giving you maximum flexibility.  
3. **Export for sharing:** When you are finished editing, go to **File \> Export As** to save your final image as a `.png` or `.jpg` file. This "flattens" the image for sharing, but you will still have your working `.xcf` file for future edits.

## Hotkeys and workflow adjustments

In case the hotkeys, workflow adjustments etc are a concern, there is this project: [PhotoGimp](https://github.com/Diolinux/PhotoGIMP). It is designed to work with the flatpak installation of Gimp, and will thus work on any Linux distribution since flatpaks are distribution-agnostic (it even works on Linux and Mac, actually). Check the link for the download; it’s hosted on GitHub.   
Note: this doesn’t change the inherent shortcomings of Gimp related to destructive editing; it purely changes the layout and look of Gimp, as well as the hotkeys.
