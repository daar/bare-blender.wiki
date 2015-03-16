The space logic has been removed in **rev 4** This wiki page will try to describe how the space logic is tied to blender itself and how it interacts.

***source/blender/makesrna/intern/rna_space.c*** 

The space_type_items enumeration holds all editor menu items.

	{SPACE_LOGIC, "LOGIC_EDITOR", ICON_LOGIC, "Logic Editor", "Game logic editing"}

You can also add a separator by adding an empty entry to the enum as seen here;

	{0, "", ICON_NONE, NULL, NULL}


***source/blender/blenloader/intern/readfile.c & source/blender/blenloader/intern/writefile.c***

The code in readfile is used to set some specific settings on reading of a specific version in the blender file. This makes the blender format forward and backward compatible.


Below is the diff that belongs to **rev 4**. 

	Index: source/blender/blenkernel/BKE_context.h
	===================================================================
	--- source/blender/blenkernel/BKE_context.h	(revision 2)
	+++ source/blender/blenkernel/BKE_context.h	(working copy)
	@@ -157,7 +157,7 @@
	 struct SpaceNla *CTX_wm_space_nla(const bContext *C);
	 struct SpaceTime *CTX_wm_space_time(const bContext *C);
	 struct SpaceNode *CTX_wm_space_node(const bContext *C);
	-struct SpaceLogic *CTX_wm_space_logic(const bContext *C);
	+//struct SpaceLogic *CTX_wm_space_logic(const bContext *C);
	 struct SpaceIpo *CTX_wm_space_graph(const bContext *C);
	 struct SpaceAction *CTX_wm_space_action(const bContext *C);
	 struct SpaceInfo *CTX_wm_space_info(const bContext *C);
	Index: source/blender/blenkernel/intern/context.c
	===================================================================
	--- source/blender/blenkernel/intern/context.c	(revision 2)
	+++ source/blender/blenkernel/intern/context.c	(working copy)
	@@ -765,6 +765,7 @@
		return NULL;
	 }
	 
	+/*
	 struct SpaceLogic *CTX_wm_space_logic(const bContext *C)
	 {
		ScrArea *sa = CTX_wm_area(C);
	@@ -772,6 +773,7 @@
			return sa->spacedata.first;
		return NULL;
	 }
	+*/
	 
	 struct SpaceIpo *CTX_wm_space_graph(const bContext *C)
	 {
	Index: source/blender/blenloader/intern/readfile.c
	===================================================================
	--- source/blender/blenloader/intern/readfile.c	(revision 2)
	+++ source/blender/blenloader/intern/readfile.c	(working copy)
	@@ -5971,12 +5971,12 @@
							
							sclip->clip = newlibadr_us(fd, sc->id.lib, sclip->clip);
							sclip->mask_info.mask = newlibadr_us(fd, sc->id.lib, sclip->mask_info.mask);
	-					}
	+					} /*
						else if (sl->spacetype == SPACE_LOGIC) {
							SpaceLogic *slogic = (SpaceLogic *)sl;
							
							slogic->gpd = newlibadr_us(fd, sc->id.lib, slogic->gpd);
	-					}
	+					} */
					}
				}
				sc->id.flag -= LIB_NEED_LINK;
	@@ -6323,12 +6323,12 @@
						sclip->mask_info.mask = restore_pointer_by_name(newmain, (ID *)sclip->mask_info.mask, USER_REAL);
						
						sclip->scopes.ok = 0;
	-				}
	+				} /*
					else if (sl->spacetype == SPACE_LOGIC) {
						SpaceLogic *slogic = (SpaceLogic *)sl;
						
						slogic->gpd = restore_pointer_by_name(newmain, (ID *)slogic->gpd, USER_ONE);
	-				}
	+				} */
				}
			}
		}
	@@ -6623,16 +6623,16 @@
				else if (sl->spacetype == SPACE_TIME) {
					SpaceTime *stime = (SpaceTime *)sl;
					BLI_listbase_clear(&stime->caches);
	-			}
	+			} /*
				else if (sl->spacetype == SPACE_LOGIC) {
					SpaceLogic *slogic = (SpaceLogic *)sl;
					
	-				/* XXX: this is new stuff, which shouldn't be directly linking to gpd... */
	+				/* XXX: this is new stuff, which shouldn't be directly linking to gpd... * /
					if (slogic->gpd) {
						slogic->gpd = newdataadr(fd, slogic->gpd);
						direct_link_gpencil(fd, slogic->gpd);
					}
	-			}
	+			} */
				else if (sl->spacetype == SPACE_SEQ) {
					SpaceSeq *sseq = (SpaceSeq *)sl;
					
	Index: source/blender/blenloader/intern/versioning_260.c
	===================================================================
	--- source/blender/blenloader/intern/versioning_260.c	(revision 2)
	+++ source/blender/blenloader/intern/versioning_260.c	(working copy)
	@@ -1743,6 +1743,7 @@
				ScrArea *sa;
				for (sa = sc->areabase.first; sa; sa = sa->next) {
					SpaceLink *sl;
	+				/*
					if ( sa->spacetype == SPACE_LOGIC)
						do_version_logic_264(&sa->regionbase);
	 
	@@ -1749,7 +1750,7 @@
					for (sl = sa->spacedata.first; sl; sl = sl->next) {
						if (sl->spacetype == SPACE_LOGIC)
							do_version_logic_264(&sl->regionbase);
	-				}
	+				} */
				}
			}
		}
	Index: source/blender/blenloader/intern/writefile.c
	===================================================================
	--- source/blender/blenloader/intern/writefile.c	(revision 2)
	+++ source/blender/blenloader/intern/writefile.c	(working copy)
	@@ -2705,10 +2705,10 @@
						
						for (path=snode->treepath.first; path; path=path->next)
							writestruct(wd, DATA, "bNodeTreePath", 1, path);
	-				}
	+				} /*
					else if (sl->spacetype==SPACE_LOGIC) {
						writestruct(wd, DATA, "SpaceLogic", 1, sl);
	-				}
	+				} */
					else if (sl->spacetype==SPACE_CONSOLE) {
						SpaceConsole *con = (SpaceConsole*)sl;
						ConsoleLine *cl;
	Index: source/blender/editors/CMakeLists.txt
	===================================================================
	--- source/blender/editors/CMakeLists.txt	(revision 2)
	+++ source/blender/editors/CMakeLists.txt	(working copy)
	@@ -43,7 +43,7 @@
		add_subdirectory(space_graph)
		add_subdirectory(space_image)
		add_subdirectory(space_info)
	-	add_subdirectory(space_logic)
	+	#add_subdirectory(space_logic)
		add_subdirectory(space_nla)
		add_subdirectory(space_node)
		add_subdirectory(space_outliner)
	Index: source/blender/editors/include/ED_screen.h
	===================================================================
	--- source/blender/editors/include/ED_screen.h	(revision 2)
	+++ source/blender/editors/include/ED_screen.h	(working copy)
	@@ -149,7 +149,7 @@
	 int     ED_operator_sequencer_active_editable(struct bContext *C);
	 int     ED_operator_image_active(struct bContext *C);
	 int     ED_operator_nla_active(struct bContext *C);
	-int     ED_operator_logic_active(struct bContext *C);
	+//int     ED_operator_logic_active(struct bContext *C);
	 int     ED_operator_info_active(struct bContext *C);
	 int     ED_operator_console_active(struct bContext *C);
	 
	Index: source/blender/editors/include/ED_space_api.h
	===================================================================
	--- source/blender/editors/include/ED_space_api.h	(revision 2)
	+++ source/blender/editors/include/ED_space_api.h	(working copy)
	@@ -54,7 +54,7 @@
	 void ED_spacetype_script(void);
	 void ED_spacetype_text(void);
	 void ED_spacetype_sequencer(void);
	-void ED_spacetype_logic(void);
	+//void ED_spacetype_logic(void);
	 void ED_spacetype_console(void);
	 void ED_spacetype_userpref(void);
	 void ED_spacetype_clip(void);
	Index: source/blender/editors/interface/resources.c
	===================================================================
	--- source/blender/editors/interface/resources.c	(revision 2)
	+++ source/blender/editors/interface/resources.c	(working copy)
	@@ -152,9 +152,10 @@
					case SPACE_NODE:
						ts = &btheme->tnode;
						break;
	+				/*
					case SPACE_LOGIC:
						ts = &btheme->tlogic;
	-					break;
	+					break; */
					case SPACE_CLIP:
						ts = &btheme->tclip;
						break;
	Index: source/blender/editors/screen/screen_ops.c
	===================================================================
	--- source/blender/editors/screen/screen_ops.c	(revision 2)
	+++ source/blender/editors/screen/screen_ops.c	(working copy)
	@@ -309,10 +309,10 @@
		return ed_spacetype_test(C, SPACE_NLA);
	 }
	 
	-int ED_operator_logic_active(bContext *C)
	+/* int ED_operator_logic_active(bContext *C)
	 {
		return ed_spacetype_test(C, SPACE_LOGIC);
	-}
	+} */
	 
	 int ED_operator_info_active(bContext *C)
	 {
	Index: source/blender/editors/space_api/spacetypes.c
	===================================================================
	--- source/blender/editors/space_api/spacetypes.c	(revision 2)
	+++ source/blender/editors/space_api/spacetypes.c	(working copy)
	@@ -61,7 +61,7 @@
	 #include "ED_sound.h"
	 #include "ED_uvedit.h"
	 #include "ED_mball.h"
	-#include "ED_logic.h"
	+//#include "ED_logic.h"
	 #include "ED_clip.h"
	 #include "ED_mask.h"
	 #include "ED_sequencer.h"
	@@ -92,7 +92,7 @@
		ED_spacetype_script();
		ED_spacetype_text();
		ED_spacetype_sequencer();
	-	ED_spacetype_logic();
	+	//ED_spacetype_logic();
		ED_spacetype_console();
		ED_spacetype_userpref();
		ED_spacetype_clip();
	@@ -115,7 +115,7 @@
		ED_operatortypes_metaball();
		ED_operatortypes_sound();
		ED_operatortypes_render();
	-	ED_operatortypes_logic();
	+	//ED_operatortypes_logic();
		ED_operatortypes_mask();
		ED_operatortypes_io();
		
	Index: source/blender/editors/util/CMakeLists.txt
	===================================================================
	--- source/blender/editors/util/CMakeLists.txt	(revision 2)
	+++ source/blender/editors/util/CMakeLists.txt	(working copy)
	@@ -61,7 +61,7 @@
		../include/ED_keyframes_edit.h
		../include/ED_keyframing.h
		../include/ED_lattice.h
	-	../include/ED_logic.h
	+	#../include/ED_logic.h
		../include/ED_markers.h
		../include/ED_mask.h
		../include/ED_mball.h
	Index: source/blender/makesdna/DNA_space_types.h
	===================================================================
	--- source/blender/makesdna/DNA_space_types.h	(revision 2)
	+++ source/blender/makesdna/DNA_space_types.h	(working copy)
	@@ -1190,7 +1190,7 @@
		SPACE_SCRIPT   = 14, /* Deprecated */
		SPACE_TIME     = 15,
		SPACE_NODE     = 16,
	-	SPACE_LOGIC    = 17,
	+	//SPACE_LOGIC    = 17,
		SPACE_CONSOLE  = 18,
		SPACE_USERPREF = 19,
		SPACE_CLIP     = 20,
	Index: source/blender/makesrna/RNA_access.h
	===================================================================
	--- source/blender/makesrna/RNA_access.h	(revision 2)
	+++ source/blender/makesrna/RNA_access.h	(working copy)
	@@ -610,7 +610,7 @@
	 extern StructRNA RNA_ThemeGraphEditor;
	 extern StructRNA RNA_ThemeImageEditor;
	 extern StructRNA RNA_ThemeInfo;
	-extern StructRNA RNA_ThemeLogicEditor;
	+//extern StructRNA RNA_ThemeLogicEditor;
	 extern StructRNA RNA_ThemeNLAEditor;
	 extern StructRNA RNA_ThemeNodeEditor;
	 extern StructRNA RNA_ThemeOutliner;
	Index: source/blender/makesrna/intern/rna_space.c
	===================================================================
	--- source/blender/makesrna/intern/rna_space.c	(revision 2)
	+++ source/blender/makesrna/intern/rna_space.c	(working copy)
	@@ -74,7 +74,7 @@
		{SPACE_CLIP, "CLIP_EDITOR", ICON_CLIP, "Movie Clip Editor", "Motion tracking tools"},
		{SPACE_TEXT, "TEXT_EDITOR", ICON_TEXT, "Text Editor", "Edit scripts and in-file documentation"},
		{SPACE_NODE, "NODE_EDITOR", ICON_NODETREE, "Node Editor", "Editor for node-based shading and compositing tools"},
	-	{SPACE_LOGIC, "LOGIC_EDITOR", ICON_LOGIC, "Logic Editor", "Game logic editing"},
	+	{0, "", ICON_NONE, NULL, NULL}, //{SPACE_LOGIC, "LOGIC_EDITOR", ICON_LOGIC, "Logic Editor", "Game logic editing"},
		{0, "", ICON_NONE, NULL, NULL},
		{SPACE_BUTS, "PROPERTIES", ICON_BUTS, "Properties", "Edit properties of active object and related datablocks"},
		{SPACE_OUTLINER, "OUTLINER", ICON_OOPS, "Outliner", "Overview of scene graph and all available datablocks"},
	@@ -249,8 +249,8 @@
				return &RNA_SpaceTimeline;
			case SPACE_NODE:
				return &RNA_SpaceNodeEditor;
	-		case SPACE_LOGIC:
	-			return &RNA_SpaceLogicEditor;
	+		/*case SPACE_LOGIC:
	+			return &RNA_SpaceLogicEditor;*/
			case SPACE_CONSOLE:
				return &RNA_SpaceConsole;
			case SPACE_USERPREF:
	@@ -3585,6 +3585,7 @@
		RNA_api_space_node(srna);
	 }
	 
	+/*
	 static void rna_def_space_logic(BlenderRNA *brna)
	 {
		StructRNA *srna;
	@@ -3594,7 +3595,7 @@
		RNA_def_struct_sdna(srna, "SpaceLogic");
		RNA_def_struct_ui_text(srna, "Space Logic Editor", "Logic editor space data");
	 
	-	/* sensors */
	+	/ * sensors * /
		prop = RNA_def_property(srna, "show_sensors_selected_objects", PROP_BOOLEAN, PROP_NONE);
		RNA_def_property_boolean_sdna(prop, NULL, "scaflag", BUTS_SENS_SEL);
		RNA_def_property_ui_text(prop, "Show Selected Object", "Show sensors of all selected objects");
	@@ -3615,7 +3616,7 @@
		RNA_def_property_ui_text(prop, "Show Active States", "Show only sensors connected to active states");
		RNA_def_property_update(prop, NC_LOGIC, NULL);
	 
	-	/* controllers */
	+	/ * controllers * /
		prop = RNA_def_property(srna, "show_controllers_selected_objects", PROP_BOOLEAN, PROP_NONE);
		RNA_def_property_boolean_sdna(prop, NULL, "scaflag", BUTS_CONT_SEL);
		RNA_def_property_ui_text(prop, "Show Selected Object", "Show controllers of all selected objects");
	@@ -3631,7 +3632,7 @@
		RNA_def_property_ui_text(prop, "Show Linked to Controller", "Show linked objects to sensor/actuator");
		RNA_def_property_update(prop, NC_LOGIC, NULL);
	 
	-	/* actuators */
	+	/ * actuators * /
		prop = RNA_def_property(srna, "show_actuators_selected_objects", PROP_BOOLEAN, PROP_NONE);
		RNA_def_property_boolean_sdna(prop, NULL, "scaflag", BUTS_ACT_SEL);
		RNA_def_property_ui_text(prop, "Show Selected Object", "Show actuators of all selected objects");
	@@ -3652,7 +3653,7 @@
		RNA_def_property_ui_text(prop, "Show Active States", "Show only actuators connected to active states");
		RNA_def_property_update(prop, NC_LOGIC, NULL);
	 
	-}
	+} */
	 
	 static void rna_def_space_clip(BlenderRNA *brna)
	 {
	@@ -3933,7 +3934,7 @@
		rna_def_space_userpref(brna);
		rna_def_node_tree_path(brna);
		rna_def_space_node(brna);
	-	rna_def_space_logic(brna);
	+	//rna_def_space_logic(brna);
		rna_def_space_clip(brna);
	 }
	 
	Index: source/blender/makesrna/intern/rna_userdef.c
	===================================================================
	--- source/blender/makesrna/intern/rna_userdef.c	(revision 2)
	+++ source/blender/makesrna/intern/rna_userdef.c	(working copy)
	@@ -2193,12 +2193,13 @@
		RNA_def_property_update(prop, 0, "rna_userdef_update");
	 }
	 
	+/*
	 static void rna_def_userdef_theme_space_logic(BlenderRNA *brna)
	 {
		StructRNA *srna;
	 //	PropertyRNA *prop;
		
	-	/* space_logic */
	+	/ * space_logic * /
		
		srna = RNA_def_struct(brna, "ThemeLogicEditor", NULL);
		RNA_def_struct_sdna(srna, "ThemeSpace");
	@@ -2207,7 +2208,7 @@
		
		rna_def_userdef_theme_spaces_main(srna);
		
	-}
	+} */
	 
	 
	 static void rna_def_userdef_theme_space_buts(BlenderRNA *brna)
	@@ -2960,11 +2961,13 @@
		RNA_def_property_struct_type(prop, "ThemeNodeEditor");
		RNA_def_property_ui_text(prop, "Node Editor", "");
	 
	+	/*
		prop = RNA_def_property(srna, "logic_editor", PROP_POINTER, PROP_NONE);
		RNA_def_property_flag(prop, PROP_NEVER_NULL);
		RNA_def_property_pointer_sdna(prop, NULL, "tlogic");
		RNA_def_property_struct_type(prop, "ThemeLogicEditor");
		RNA_def_property_ui_text(prop, "Logic Editor", "");
	+	*/
		
		prop = RNA_def_property(srna, "outliner", PROP_POINTER, PROP_NONE);
		RNA_def_property_flag(prop, PROP_NEVER_NULL);
	@@ -3089,7 +3092,7 @@
		rna_def_userdef_theme_space_info(brna);
		rna_def_userdef_theme_space_userpref(brna);
		rna_def_userdef_theme_space_console(brna);
	-	rna_def_userdef_theme_space_logic(brna);
	+	//rna_def_userdef_theme_space_logic(brna);
		rna_def_userdef_theme_space_clip(brna);
		rna_def_userdef_theme_colorset(brna);
		rna_def_userdef_themes(brna);
	Index: source/blender/python/intern/bpy_rna_callback.c
	===================================================================
	--- source/blender/python/intern/bpy_rna_callback.c	(revision 2)
	+++ source/blender/python/intern/bpy_rna_callback.c	(working copy)
	@@ -170,7 +170,7 @@
		if (srna == &RNA_SpaceNLA)              return SPACE_NLA;
		if (srna == &RNA_SpaceTimeline)         return SPACE_TIME;
		if (srna == &RNA_SpaceNodeEditor)       return SPACE_NODE;
	-	if (srna == &RNA_SpaceLogicEditor)      return SPACE_LOGIC;
	+	//if (srna == &RNA_SpaceLogicEditor)      return SPACE_LOGIC;
		if (srna == &RNA_SpaceConsole)          return SPACE_CONSOLE;
		if (srna == &RNA_SpaceUserPreferences)  return SPACE_USERPREF;
		if (srna == &RNA_SpaceClipEditor)       return SPACE_CLIP;