Welcome to the TweakMyCar wiki!


Source code:

**using System;**
**using System.Windows.Forms;**
**using GTA;**
**using GTA.Native;**

**public class TweakMyCar : Script**
**{**
    **public TweakMyCar()**
    **{**
        
        **View.MenuTransitions = true;**

        **KeyDown += OnKeyDown;**
    **}**

    **void OnKeyDown(object sender, KeyEventArgs e)**
    **{**
        **if (e.KeyCode == Keys.F8)**
        **{**
            **if (View.ActiveMenus == 0)**
                **MainMenu();**
        **}**
    **}**

    **#region Menu**

    **void MainMenu()**
    **{**
        **View.AddMenu(new GTA.Menu("Tweak My Car", new GTA.MenuItem[] {**
            
            **new MenuButton("Customize", OpenCustomizationMenu)**
            
        **}));**
    **}**

    **void OpenCustomizationMenu()**
    **{**
        **View.AddMenu(new GTA.Menu("Customize", new GTA.MenuItem[] {**
            **new MenuButton("Tint Windows", tintwindows),**
            **new MenuButton("Spoiler", addspoiler),**
			**new MenuButton("Front Bumper", addbumper),**
			**new MenuButton("Rear Bumper", addrearbumper),**
			**new MenuButton("Hood", addhood)**
            
        **}));**
    **}**

    

    

    **#endregion**

    **#region Commands**
	
	**void tintwindows()**
	**{**
		**Function.Call(Hash.SET_VEHICLE_MOD_KIT, vehicle.handle, 0);**
		**player.Character.CurrentVehicle.Window.Tint = VehicleWindowTint.Limo;**
		**UI.Notify("Windows has been tinted")**
	
	**}**
	
	**void addspoiler()**
	**{**
		**Function.Call(Hash.SET_VEHICLE_MOD_KIT, vehicle.handle, 0);**
		**var vehicle = player.CurrentVehicle**
		**vehicle.SetMod(VehicleMod.Spoiler, 2, true);**
		**UI.Notify("Spoiler has been added")**
	
		
	**}	**
	
	**void addbumper()**
	**{**
		**Function.Call(Hash.SET_VEHICLE_MOD_KIT, vehicle.handle, 0);**
		**var vehicle = player.CurrentVehicle**
		**vehicle.SetMod(VehicleMod.FrontBumper, 3, true);**
		**UI.Notify("Front Bumper has been installed")**
	
		
	**}	**
	
	**void addrearbumper()**
	**{**
		**Function.Call(Hash.SET_VEHICLE_MOD_KIT, vehicle.handle, 0);**
		**var vehicle = player.CurrentVehicle**
		**vehicle.SetMod(VehicleMod.RearBumper, 3, true);**
		**UI.Notify("Rear Bumper has been installed")**
	
		
	**}**
	
	**void Hood()**
	**{**
		**Function.Call(Hash.SET_VEHICLE_MOD_KIT, vehicle.handle, 0);**
		**var vehicle = player.CurrentVehicle**
		**vehicle.SetMod(VehicleMod.RearBumper, 3, true);**
		**UI.Notify("Hood has been installed")**
	**}**
	
	**#endregion**
	
**}**