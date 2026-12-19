from Bio.Seq import Seq
from Bio import Blast, Entrez, SeqIO
from datetime import datetime
import re, subprocess
from urllib.error import HTTPError

ACCESSION_PATTERN = re.compile(r"[A-Z]{1,2}_?\d{5,9}(\.\d+)?")

def control_module():
    """
    This function is used to control the entire pipeline by calling each of the functions below.
    :return: None
    """
    Entrez.email, Blast.email = "jacobirwin@unomaha.edu", "jacobirwin@unomaha.edu"
    try:
        determined_input_type, sequence, accession_info = user_input_module()
        taxon = blast_taxonomy_filter(accession_info) if accession_info else None
        blast_program, updated_sequence = blast_determination(determined_input_type, sequence)
        directory = make_folder(determined_input_type, accession_info)
        file_path = blast_search(blast_program, updated_sequence, directory, taxon) # Given directory now
        unaligned_fasta, ortholog_species = parse_blast_results(file_path, directory, sequence,
                                              blast_program, accession_info, taxon)
        aligned_fasta = muscle_align(unaligned_fasta, directory)
        create_tree(aligned_fasta, directory, ortholog_species)
    except IOError as e:
        print(f"Network connection failed -> {e}")

def user_input_module():
    """
    This function prompts users to input their sequence and calls another function to validate their input.
    :return:
    determined_input_type: string
    sequence: string
    accession_info: dictionary (or None)
    """
    print("Welcome to the Automated BLAST-Phylogeny Pipeline.")
    print("This tool will accept a sequence and generate a phylogenetic tree of its top \"N\" orthologs and paralogs.\n")

    while True:
        user_input = (input("Please input your DNA/RNA/Protein sequence or Accession: \n> ")).strip()
        if user_input == "":
            print("No input received.")
            continue
        if "\n" not in user_input and not ACCESSION_PATTERN.fullmatch(user_input.upper()):
            while True:
                try:
                    line = input()
                except EOFError:
                    break
                if line.strip() == "":
                    break
                user_input += f"\n{line}"

        if ACCESSION_PATTERN.fullmatch(user_input.upper()):
            parsed = user_input.upper()
        else:
            sequence_lines = []
            for line in user_input.splitlines():
                if line.strip().startswith(">"):
                    if sequence_lines:
                        print("Multiple FASTA records detected -> only the first will be used.")
                        break
                    continue
                sequence_lines.append(line)
            parsed = re.sub(r"[\s\d]", "", "".join(sequence_lines)).upper().rstrip("*")
            if parsed == "":
                print("No sequence found in input.")
                continue
        try:
            is_accession, det_input_type = validate_input(parsed)
        except ValueError as e:
            print(e)
            continue
        if is_accession:
            try:
                database = "" # Determining database to use
                if det_input_type == "Protein":
                    database = "protein"
                if "DNA" in det_input_type or "RNA" in det_input_type:
                    database = "nucleotide"

                # Grabbing info about sequence
                handle = Entrez.efetch(db=database, id=parsed, retmode="text", rettype="gb")
                efetch_results = SeqIO.read(handle, "genbank")
                accession_info = {
                    "accession": efetch_results.id,
                    "definition": efetch_results.description,
                    "organism": efetch_results.annotations["organism"],
                    "taxonomy": efetch_results.annotations["taxonomy"],
                    "sequence": efetch_results.seq,
                    "efetch_output": efetch_results
                }
                print(f"Sequence successfully identified -> {accession_info.get('definition')}\n")
                return det_input_type, accession_info.get("sequence"), accession_info
            except (ValueError, HTTPError) as e:
                if isinstance(e, HTTPError) and e.code not in (400, 404):
                    raise  # Server problem, not a bad accession
                print("Please input a valid accession.")
                print(e)
        elif det_input_type is not None:
            print(f"Sequence accepted -> {det_input_type}, {len(parsed)} residues.")
            return det_input_type, parsed, None

def validate_input(user_input):
    """
    This function is used to validate the user input for BLAST searches by determining the input type.
    :param user_input: user submission and can be any type of input
    :return:
    is_accession: boolean value to tell program if input is an accession
    det_input_type: string value indicating the input type
    """
    user_input_set = set(user_input.upper())
    amino_acid_code = set("ACDEFGHIKLMNPQRSTVWYXBZUO*")

    # Accession search using RefSeq prefixes
    if ACCESSION_PATTERN.fullmatch(user_input):
        ref_seq_prefixes = {"AC_": "Genomic/DNA", "NC_": "Genomic/DNA", "NG_": "Genomic/DNA",
                            "NT_": "Genomic/DNA", "NW_": "Genomic/DNA", "NZ_": "Genomic/DNA",
                            "NM_": "mRNA", "NR_": "Non-coding RNA", "XM_": "mRNA",
                            "XR_": "Non-coding RNA", "AP_": "Protein", "NP_": "Protein",
                            "YP_": "Protein", "XP_": "Protein", "WP_": "Protein"}
        det_input_type = ref_seq_prefixes.get(user_input[:3])
        if det_input_type is None:
            raise ValueError("Unsupported accession prefix.")
        return True, det_input_type
    # Determining if input is protein/DNA/RNA
    elif user_input_set.union(amino_acid_code) == amino_acid_code:
        dna_rna_ref = set("ACTGUN")
        # Detecting if DNA/RNA, if not DNA/RNA then it's Protein
        if user_input_set.union(dna_rna_ref) == dna_rna_ref:
            return False, "DNA-RNA"
        return False, "Protein"
    # Input is an invalid type and does not match any pattern
    else:
        bad_characters = " ".join(sorted(user_input_set - amino_acid_code))
        raise ValueError(f"Invalid sequence submitted (unrecognized characters: {bad_characters}).")

def blast_taxonomy_filter(accession_info):
    taxonomy = accession_info.get("taxonomy")
    if not taxonomy:
        return None
    while True:
        user_input = input("Would you like to filter by taxonomy? (y/n) \n> ").strip().lower()
        if user_input == "n":
            return None
        elif user_input == "y":
            options = list(taxonomy) + [accession_info["organism"]]
            print(options)
            for i, name in enumerate(options, 1):
                print(f"{i:>2}. {name}")
            while True:
                choice = input("Enter the number of the group to restrict hits to "
                               "(or 'b' to go back)\n> ").strip().lower()
                if choice == "b":
                    break
                if choice.isdigit() and 1 <= int(choice) <= len(options):
                    name = options[int(choice) - 1]
                    return name
                print("Please enter a number from the list.")
        else:
            print("Please input a valid option.")

def blast_determination(input_type, sequence):
    """
    This function takes in the determined input type as well as the sequence to
    :param input_type: input type determined by validate_input
    :param sequence: user input or sequence derived from accession
    :return:
    blast_algorithm: string containing the user selected blast algorithm
    sequence/updated_sequence: string containing the sequence, will only be updated if it's mRNA
    """
    blast_algorithm = ""
    # If protein, check if user wants it to be blastp or tblastn
    if input_type == "Protein":
        print("\nWhich search algorithm would you like to use?")
        while blast_algorithm != "blastp" and blast_algorithm != "tblastn":
            blast_algorithm = input("1. blastp\n" # (Protein to Protein)
                                    "2. tblastn\n> ").strip().lower() # (Protein to DNA)
            if "1" in blast_algorithm or "blastp" in blast_algorithm:
                blast_algorithm = "blastp"
            elif "2" in blast_algorithm or "tblastn" in blast_algorithm:
                blast_algorithm = "tblastn"
            else:
                blast_algorithm = ""
        return blast_algorithm, sequence

    elif input_type == "Non-coding RNA":
        print("\nNon-coding RNA is not translated and so the only option is blastn.")
        return "blastn", sequence

    elif "RNA" in input_type or "DNA" in input_type:
        updated_sequence = sequence
        if "U" in str(sequence).upper():
            print(f"Your mRNA sequence will be back transcribed to DNA.")
            updated_sequence = Seq(sequence).back_transcribe()
        print("\nWhich search algorithm would you like to use?")
        while blast_algorithm != "blastn" and blast_algorithm != "blastx":
            blast_algorithm = input("1. blastn\n"  # (DNA to DNA)
                                    "2. blastx\n> ").strip().lower()  # (DNA to Protein)
            if "1" in blast_algorithm or "blastn" in blast_algorithm:
                blast_algorithm = "blastn"
            elif "2" in blast_algorithm or "blastx" in blast_algorithm:
                blast_algorithm = "blastx"
            else:
                blast_algorithm = ""
        return blast_algorithm, updated_sequence
    else:
        raise ValueError("No BLAST Program determined")

def make_folder(det_input_type, accession_info):
    """
    This function creates a folder to store all results from the pipeline using preliminary data
    :param det_input_type: string containing input type
    :param accession_info: dictionary (or None) containing accession information
    :return: string containing name of unique folder
    """
    try:
        if accession_info is not None:
            directory = f"{datetime.now().strftime('%Y-%m-%d_%H:%M:%S')}_{accession_info.get('accession')}"
        else:
            directory = f"{datetime.now().strftime('%Y-%m-%d_%H:%M:%S')}_{det_input_type}_sequence"
        subprocess.run(f"mkdir {directory}", shell=True)
        return directory
    except FileExistsError:
        print("Results folder already exists.")

def blast_search(blast_algorithm, updated_sequence, directory, taxon = None):
    """
    Function that submits the BLAST query to NCBI's BLAST servers
    :param blast_algorithm: string containing the user selected blast algorithm
    :param updated_sequence: string containing the DNA/RNA/protein sequence
    :param directory: string containing the results folder name
    :param taxon: string containing the potential filter for the blast search
    :return: string containing name of the BLAST output file
    """
    database = ""
    entrez_query = f'"{taxon}"[Organism]' if taxon else None
    if blast_algorithm == "blastn" or blast_algorithm == "tblastn":
        database = "core_nt"
    elif blast_algorithm == "blastp" or blast_algorithm == "blastx":
        database = "clustered_nr"
    if taxon and database == "clustered_nr":
        database = "nr"

    print("Blast query submitted. Note that queries may take longer than anticipated, please be patient.")
    try:
        result_output = Blast.qblast(blast_algorithm, database, updated_sequence,
                                     entrez_query=entrez_query, hitlist_size=250 if taxon else 50)
        # Saving Blast results as XML file
        file = f"{directory}/{blast_algorithm}_query.xml"
        with open(file, "wb") as out_stream:
            out_stream.write(result_output.read())
        return file
    except IOError as e:
        print(f"{e}\nBlast query failed.")

def fasta_entry(seq_id, description, sequence, width=70):
    """
    Formats a single FASTA record
    :param seq_id: string containing the sequence identifier (first token of the header)
    :param description: string containing the header description
    :param sequence: Seq or string containing the sequence
    :param width: integer line width for wrapping the sequence
    :return: string containing the FASTA entry
    """
    sequence = str(sequence)
    wrapped = "\n".join(sequence[i:i + width] for i in range(0, len(sequence), width))
    return f">{seq_id} {description}\n{wrapped}\n"

def parse_blast_results(file_name, directory, query_sequence, blast_program,
                        accession_info=None, num_targets=10, taxon=None):
    """
    Function that parses through file to grab top N hits while filtering out synthetic/artificial sequences
    :param file_name: BLAST output file name
    :param directory: string containing the results folder name
    :param query_sequence: Seq or string containing the (possibly back-transcribed) query sequence
    :param blast_program: string containing the BLAST program that was run
    :param accession_info: dictionary (or None) containing accession information for the query
    :param num_targets: integer containing the number of targets to grab for alignment
    :param taxon: string containing the potential filter for the blast search
    :return:
    unaligned_fasta: string containing FASTA file name
    orthologs_species: dictionary linking each species to the accession used for it in the FASTA file
    """
    BLOCK_PATTERN = re.compile(r"\b(synthetic|vector|construct)\b", re.IGNORECASE)
    database = ""
    # Used later for efetch batch queries
    if blast_program in ("blastp", 'blastx'):
        database = "protein"
    if blast_program in ("blastn", 'tblastn'):
        database = "nucleotide"
    with open(file_name, "rb") as file_reader:
        results = Blast.read(file_reader)

    fasta_string = ""
    orthologs_species = {}  # Species -> accession (matches the sequence names in the FASTA and the tree)
    if blast_program in ("blastp", "blastn", "blastx"):
        if accession_info is not None:
            query_id = accession_info["efetch_output"].name
            query_description = accession_info["definition"]
            # Seeding the species dictionary so a near-identical record from the query's own species
            # (e.g. a cluster representative) doesn't get added as a second copy of the query
            orthologs_species[accession_info["organism"]] = query_id
        else:
            query_id = "QUERY"
            query_description = "user-submitted sequence"
        fasta_string += fasta_entry(query_id, query_description, query_sequence)
    else:
        print(f"Note: {blast_program} query and hits are different molecule types, "
              f"so the query sequence was not added to the alignment.")

    index, hits_collected = 0, 0
    while hits_collected < num_targets and index < len(results):
        batch = results[index:index + 10]
        index += 10
        efetch_ids = [hit.target.name for hit in batch if not BLOCK_PATTERN.search(hit.target.description)]
        if not efetch_ids:
            continue
        try:
            handle = Entrez.efetch(db=database, id=efetch_ids, rettype="gb", retmode="text")
            records = list(SeqIO.parse(handle, "genbank"))
        except (AttributeError, ValueError) as e:
            print(f"Skipping a batch of hits that could not be parsed -> {e}")
            continue
        for record in records:
            if hits_collected >= num_targets:
                break
            organism = record.annotations.get("organism")
            if organism is None or organism in orthologs_species or organism == "synthetic construct":
                continue
            lineage = list(record.annotations.get("taxonomy", [])) + [organism]
            if taxon and taxon not in lineage:
                continue
            orthologs_species[organism] = record.name
            hits_collected += 1
            fasta_string += fasta_entry(record.name, record.description, record.seq)

    if hits_collected < num_targets:
        print(f"Warning: only {hits_collected} of {num_targets} requested hits passed filtering.")
    unaligned_fasta = f"{directory}/unaligned_fasta.fasta"
    with open(unaligned_fasta, "w") as output_handle:
        output_handle.write(fasta_string)
    return unaligned_fasta, orthologs_species

def muscle_align(unaligned_fasta, directory):
    """
    Function that calls muscle alignment tool to perform alignment and add gaps to sequences for multiple
    sequence alignment
    :param unaligned_fasta: string containing name of unaligned fasta file for alignment
    :param directory: string containing the results folder name
    :return: string containing name of output file
    """
    output_file = f"{directory}/aligned_seq.fasta"
    muscle_output = subprocess.run(f"tools/muscle -align {unaligned_fasta} -output {output_file}",
                                   shell=True, capture_output=True)
    with open(f"{directory}/muscle_console.txt", "w") as output_handle:
        output_handle.write(str(muscle_output))
    return output_file

def create_tree(aligned_fasta, directory, orthologs):
    """
    Function that creates tree of aligned sequences using IQ-Tree v3
    :param aligned_fasta: string containing name of aligned fasta file
    :param directory: string containing the results folder name
    :param orthologs: set containing names of orthologs
    :return: None
    """
    from Bio import Phylo
    from io import StringIO
    iq_tree_output = subprocess.run(f"tools/iqtree/bin/iqtree3 -s {aligned_fasta} -nt AUTO -B 1000", shell=True, capture_output=True)
    with open(f"{directory}/iq_tree_console.txt", "w") as output_handle:
        output_handle.write(str(iq_tree_output))

    with open(f"{directory}/aligned_seq.fasta.contree", "r") as output_handle:
        newick = output_handle.read()
    tree = Phylo.read(StringIO(newick), "newick")
    accession_to_species = {accession: species for species, accession in orthologs.items()}
    for leaf in tree.get_terminals():
        leaf.name = accession_to_species.get(leaf.name, leaf.name)
    print("\nPipeline-Generated Tree:")
    Phylo.draw_ascii(tree)

if __name__ == "__main__":
    control_module()
