 Online Art Gallery

## 📌 Project Overview
**Website:** [[Naranjovelilla.com](https://naranjovelilla.com/)](https://naranjovelilla.com)  
**Purpose:** Online Art Gallery  
**Technologies Used:** WordPress, Elementor, Elementor Pro, Custom Post Types (CPT UI), Advanced Custom Fields (ACF)  

This project was developed to enable the addition of artworks and artists into WordPress and to display:
- Each artwork with its assigned artist.
- Each artist with all the artworks linked to them.
- On an artwork page, other artworks from the same artist.

## 📌 Custom Post Types (CPT)
### 1️⃣ **Artworks (`obras-de-arte`)**
- **Label:** Obras
- **Singular Label:** Obra
- **Description:** Available artworks
- **Has archive:** ✅ Yes
- **Public:** ✅ Yes
- **Show in REST API:** ✅ Yes
- **Menu Icon:** `dashicons-format-image`
- **Supports:** Title
- **Rewrite Enabled:** ✅ Yes

### 2️⃣ **Artists (`autores`)**
- **Label:** Autores
- **Singular Label:** Autor
- **Public:** ✅ Yes
- **Has archive:** ✅ Yes
- **Show in REST API:** ✅ Yes
- **Menu Icon:** `dashicons-admin-users`
- **Supports:** Title
- **Rewrite Enabled:** ✅ Yes

## 📌 Advanced Custom Fields (ACF)
### **Artist Fields (`autores`)**
- **nombre_del_autor** (Text)
- **ano_nacimiento** (Text)
- **ano_muerte** (Text)
- **bio_del_artista** (Textarea)
- **perfil_instagram** (URL)
- **website** (URL)
- **foto_del_artista** (Image)
- **obras_del_artista** (Post Object - Linked to Artworks)

### **Artwork Fields (`obras-de-arte`)**
- **nombre_de_la_obra** (Text)
- **nombre_del_autor** (Post Object - Linked to Artists)
- **fecha_nacimiento_autor** (Text)
- **dimensiones_de_la_obra** (Text)
- **descripcion_de_obra** (Textarea)
- **material_o_tecnica_de_elaboracion** (Text)
- **peso_aproximado** (Text)
- **ano_de_la_obra** (Text)
- **imagen_de_la_obra** (Image)

## 📌 Implemented Shortcodes
### **1️⃣ Display Artworks of an Author (`[obras_autor]`)
```php
function mostrar_obras_del_autor_shortcode() {
    global $wpdb;

    $autor_obj = get_queried_object();

    if (!$autor_obj || get_post_type($autor_obj->ID) !== 'autores') {
        error_log("DEBUG: ❌ No se pudo identificar al autor.");
        return '<p>Error: No se pudo identificar al autor.</p>';
    }

    $autor_id = strval($autor_obj->ID);
    $autor_nombre = get_the_title($autor_id);

    error_log("DEBUG: ✅ Página de autor detectada. ID del autor: " . $autor_id);

    $query_meta = $wpdb->get_results(
        $wpdb->prepare(
            "SELECT post_id FROM wpni_postmeta WHERE meta_key IN ('Nombre_del_autor', 'nombre_del_autor')
             AND meta_value IN (%s, %s)",
            $autor_id, $autor_nombre
        )
    );

    $obras_ids = wp_list_pluck($query_meta, 'post_id');

    if (!empty($obras_ids)) {
        $obras_query = new WP_Query(array(
            'post_type'      => 'obras-de-arte',
            'posts_per_page' => -1,
            'post_status'    => 'publish',
            'post__in'       => $obras_ids,
        ));
    } else {
        return '<p>No hay obras asociadas a este autor.</p>';
    }

    if ($obras_query->have_posts()) {
        ob_start();
        ?>
        <div class="obras-del-autor">
            <h2>Obras de este Autor</h2>
            <div class="elementor-obras-loop">
                <?php while ($obras_query->have_posts()) : $obras_query->the_post(); ?>
                    <div class="obra-item">
                        <?php
                        $imagen_id = get_post_meta(get_the_ID(), 'imagen_de_la_obra', true);
                        $imagen_url = wp_get_attachment_image_url($imagen_id, 'large');

                        if ($imagen_url) {
                            echo '<a href="' . get_permalink() . '"><img src="' . esc_url($imagen_url) . '" alt="' . get_the_title() . '"></a>';
                        }
                        ?>
                        <div class="obra-info">
                            <h3><?php the_title(); ?></h3>
                            <p><strong>Dimensiones:</strong> <?php echo get_post_meta(get_the_ID(), 'Dimensiones_de_la_Obra', true); ?></p>
                            <p><strong>Material/Técnica:</strong> <?php echo get_post_meta(get_the_ID(), 'material_o_tecnica_de_elaboracion', true); ?></p>
                            <p><strong>Peso:</strong> <?php echo get_post_meta(get_the_ID(), 'peso_aproximado', true); ?> kg</p>
                            <p><strong>Año de la obra:</strong> <?php echo get_post_meta(get_the_ID(), 'ano_de_la_obra', true); ?></p>
                        </div>
                    </div>
                <?php endwhile; ?>
            </div>
        </div>
        <?php
        wp_reset_postdata();
        return ob_get_clean();
    } else {
        return '<p>No hay obras asociadas a este autor.</p>';
    }
}
add_shortcode('obras_autor', 'mostrar_obras_del_autor_shortcode');
```

### **2️⃣ Display Author in an Artwork (`[acf_autor]`)
```php
function mostrar_autor_de_obra_shortcode() {
    if (!is_singular('obras-de-arte')) {
        return '<p>Error: Este shortcode solo funciona en una obra.</p>';
    }

    global $wpdb;
    $obra_id = get_the_ID();
    $autor_id = get_post_meta($obra_id, 'Nombre_del_autor', true);

    if (is_numeric($autor_id) && $autor_id > 0) {
        $autor_nombre = get_the_title($autor_id);
        $autor_url = get_permalink($autor_id);
    } else {
        return '<p>No se encontró un autor asignado.</p>';
    }

    return '<p><strong>Autor:</strong> <a href="' . esc_url($autor_url) . '" style="color:#7B6A5A; text-decoration: none;">' . esc_html($autor_nombre) . '</a></p>';
}
add_shortcode('acf_autor', 'mostrar_autor_de_obra_shortcode');
```

## 📌 **Future Enhancements**
- Improved filtering options for artworks.
- AJAX-based search for artists.
- Elementor widgets for easier artwork display.

---
📌 **Author:** [[Juanpasalazar](https://github.com/juanpasalazar)](https://github.com/juanpasalazar)  
📌 **Company:** [[Agencia ParamoAds](https://paramoads.com/)](https://paramoads.com)