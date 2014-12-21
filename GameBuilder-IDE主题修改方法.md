* 编辑theme.json

theme.json里定义了代码编辑器[ace](http://ace.c9.io/)的主题，[jquery-ui](http://jqueryui.com/)的主题和主界面上各种控件的主题。示例如下：

```
{
	"imagesURL": "images.json",
	"jqueryTheme":"default",
	"codeEditorTheme":"ace/theme/github",
	"widgets": {
		"menu": {
			"state-normal": {
				"bgImage": "bgimage_menu.png"
			}
		},
		"toolbar": {
			"state-normal": {
				"bgImage": "bgimage_toolbar_normal.png"
			},
			"state-selected": {
				"bgImage": "bgimage_toolbar_selected.png"
			}
		},
		"dialog": {
			"state-normal": {
				"bgImage": "bgimage_dialog.png"
			}
		},
		"titlebar": {
			"state-normal": {
				"font": "13pt bold sans-serif ",
				"textColor": "#000000",
				"fillColor": "rgba(0,0,0,0)"
			}
		},
		"menu-bar": {
			"state-normal": {
				"bgImage": "bgimage_menu_bar.png"
			}
		},
		"tips": {
			"state-normal": {
				"textColor": "#303030",
				"font": "14pt bold sans-serif",
				"bgImage": "bgimage_tips.png"
			}
		},
		"contextmenu-bar": {
			"state-normal": {
				"bgImage": "bgimage_context_menu.png"
			}
		},
		"menubar.item": {
			"state-normal": {
				"font": "13pt bold sans-serif",
				"textColor": "Black"
			},
			"state-active": {
				"font": "13pt sans-serif",
				"textColor": "Black",
				"bgImage": "bgimage_menu_bar_item_active.png"
			},
			"state-over": {
				"font": "13pt sans-serif",
				"textColor": "Black",
				"bgImage": "bgimage_menu_bar_item_over.png"
			},
			"state-disable": {
				"font": "13pt sans-serif",
				"textColor": "Gray"
			}
		},
		"menubar.button": {
			"state-normal": {
				"font": "10pt bold sans-serif",
				"textColor": "Black"
			},
			"state-active": {
				"textColor": "Black",
				"font": "10pt bold sans-serif",
				"bgImage": "bgimage_menu_bar_item_active.png"
			},
			"state-over": {
				"textColor": "Black",
				"font": "10pt bold sans-serif",
				"bgImage": "bgimage_menu_bar_item_over.png"
			},
			"state-disable": {
				"font": "10pt bold sans-serif",
				"textColor": "Gray"
			}
		},
		"contextmenu.item": {
			"state-normal": {
				"textColor": "Black",
				"font": "14pt bold sans-serif",
				"bgImage": "bgimage_context_menu_item_normal.png"
			},
			"state-active": {
				"textColor": "Black",
				"font": "14pt bold sans-serif",
				"bgImage": "bgimage_context_menu_item_active.png"
			},
			"state-over": {
				"textColor": "Black",
				"font": "14pt bold sans-serif",
				"bgImage": "bgimage_context_menu_item_over.png"
			},
			"state-disable": {
				"textColor": "Gray",
				"font": "14pt bold sans-serif",
				"bgImage": "bgimage_context_menu_item_disable.png"
			}
		},
		"menu.item": {
			"state-normal": {
				"textColor": "Black",
				"font": "13pt bold sans-serif",
				"bgImage": "bgimage_menu_item_normal.png"
			},
			"state-active": {
				"textColor": "Black",
				"font": "13pt bold sans-serif",
				"bgImage": "bgimage_menu_item_active.png"
			},
			"state-over": {
				"textColor": "Black",
				"font": "13pt bold sans-serif",
				"bgImage": "bgimage_menu_item_over.png"
			},
			"state-disable": {
				"textColor": "Gray",
				"font": "12pt bold sans-serif",
				"bgImage": "bgimage_menu_item_disable.png"
			}
		},
		"menuitem.component": {
			"state-normal": {
				"textColor": "Black",
				"font": "13pt bold sans-serif",
				"bgImage": "bgimage_component_item_normal.png"
			},
			"state-active": {
				"textColor": "Black",
				"font": "13pt bold sans-serif",
				"bgImage": "bgimage_component_item_active.png"
			},
			"state-over": {
				"textColor": "Black",
				"font": "13pt bold sans-serif",
				"bgImage": "bgimage_component_item_over.png"
			},
			"state-disable": {
				"textColor": "Gray",
				"font": "12pt bold sans-serif",
				"bgImage": "bgimage_component_item_disable.png"
			}
		},
		"menuitem.window": {
			"state-normal": {
				"textColor": "Black",
				"font": "13pt bold sans-serif",
				"bgImage": "bgimage_window_item_normal.png"
			},
			"state-active": {
				"textColor": "Black",
				"font": "13pt bold sans-serif",
				"bgImage": "bgimage_window_item_active.png"
			},
			"state-over": {
				"textColor": "Black",
				"font": "13pt bold sans-serif",
				"bgImage": "bgimage_window_item_over.png"
			},
			"state-disable": {
				"textColor": "Gray",
				"font": "12pt bold sans-serif",
				"bgImage": "bgimage_window_item_disable.png"
			}
		},
		"tab-button": {
			"state-normal": {
				"textColor": "#000000",
				"font": "13pt bold sans-serif ",
				"bgImage": "bgimage_tab_button_normal.png"
			},
			"state-normal-current": {
				"textColor": "#000000",
				"font": "13pt bold sans-serif ",
				"bgImage": "bgimage_tab_button_normal_current.png"
			},
			"state-active": {
				"textColor": "#000000",
				"font": "13pt bold sans-serif ",
				"bgImage": "bgimage_tab_button_active.png"
			},
			"state-over": {
				"textColor": "#000000",
				"font": "13pt bold sans-serif ",
				"bgImage": "bgimage_tab_button_over.png"
			}
		},
		"vscroll-bar": {
			"state-normal": {
				"fillColor": "#d6d6d6",
				"textColor": "#9b9d9e"
			},
			"state-active": {
				"fillColor": "#d6d6d6",
				"textColor": "#787878"
			}
		},
		"hscroll-bar": {
			"state-normal": {
				"fillColor": "#d6d6d6",
				"textColor": "#9b9d9e"
			},
			"state-active": {
				"fillColor": "#d6d6d6",
				"textColor": "#787878"
			}
		},
		"grid-view": {
			"state-normal": {
				"fillColor": "#FDFDFD",
				"lineColor": "#B6B6B6",
				"lineWidth": 1
			}
		},
		"tree-view": {
			"state-normal": {
				"fillColor": "#FDFDFD",
				"lineColor": "#B6B6B6",
				"lineWidth": 1
			}
		},
		"tree-item": {
			"state-normal": {
				"font": "13pt bold sans-serif ",
				"textColor": "#202020"
			},
			"state-active": {
				"font": "13pt bold sans-serif ",
				"textColor": "#000000"
			},
			"state-over": {
				"font": "14pt bold sans-serif ",
				"textColor": "#000000"
			},
			"state-selected": {
				"font": "13pt bold sans-serif ",
				"fillColor": "#3875d6",
				"textColor": "#ffffff"
			},
			"state-disable": {
				"font": "13pt bold sans-serif ",
				"textColor": "Gray"
			}
		},
		"accordion-item": {
			"state-normal": {
				"textColor": "Black",
				"font": "13pt bold sans-serif",
				"bgImage": "bgimage_ccordion_item_normal.png"
			},
			"state-active": {
				"textColor": "Black",
				"font": "13pt bold sans-serif",
				"bgImage": "bgimage_ccordion_item_active.png"
			},
			"state-over": {
				"textColor": "Black",
				"font": "13pt bold sans-serif",
				"bgImage": "bgimage_ccordion_item_over.png"
			},
			"state-disable": {
				"textColor": "Gray",
				"font": "12pt bold sans-serif",
				"bgImage": "bgimage_ccordion_item_normal.png"
			}
		}
	}
}
```

* 修改icons目录里的各个图片，然后用[TexturePacker](https://www.codeandweb.com/texturepacker)合并，生成一个大图（合并时格式采用JSON Hash，算法采用basic），文件名与上面的配置文件保持一致，缺省为images.json和images.png。

* 加载到IDE中测试。在本地建一个HTTPD服务器，把前面生成的theme.json,images.json和images.png放到服务器的目录中。启动服务器，然后访问gamebuilder带上theme-url参数，theme-url为theme.json的URL。示例：

http://osgames.duapp.com/gamebuilder.php?theme-url=http://192.168.1.168/ide/images/dark/theme.json